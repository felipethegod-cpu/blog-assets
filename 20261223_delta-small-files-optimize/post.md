---
title: 'Small Files in Delta Lake: OPTIMIZE, Clustering and VACUUM'
description: 100 files became 1, then 5 sorted ones, and a query needed a single file. What each command does and what it does not.
tags:
- databricks
- spark
- dataengineering
- performance
series: Databricks from Scratch for AWS Data Engineers
cover_image: cover.png
publish_at: '2027-02-16T09:00:00-03:00'
---

A table that receives a little data every few minutes ends up with thousands of tiny files. Each query has to list and open them all, and most of the time goes into opening files, not reading data.

Delta has three tools for this, and they are often mixed up: `OPTIMIZE` joins files, clustering decides which rows go together, and `VACUUM` deletes what is left behind. Here they run on a small table, and we count the files after each step.

The setup is open source Spark 4.3 and Delta 4.5 on one machine. On Databricks the commands are the same, but the platform does part of this for you, as you will see at the end.

## Create the problem

400 thousand rows, written in 4 loads of 25 files each:

```python
from pyspark.sql import functions as F

events = spark.range(400_000).select(
    "id",
    (F.rand(1) * 5000).cast("int").alias("customer"),
    (F.rand(2) * 100).alias("amount"),
)
for load in range(4):
    part = events.where(F.col("id") % 4 == load).repartition(25)
    part.write.format("delta").mode("append").saveAsTable("events")

spark.sql("DESCRIBE DETAIL events").select("numFiles").show()  # 100
```

100 files for about 7 MB. To find one customer, Spark reads all 100, because that customer can be in any of them.

## OPTIMIZE joins files

```sql
OPTIMIZE events
```

```text
+-------------+---------------+
|numFilesAdded|numFilesRemoved|
+-------------+---------------+
|            1|            100|
+-------------+---------------+
```

One file instead of 100. The data is the same, and readers are not interrupted: they keep using the old files until the new commit is ready.

For a table of this size, we are done. In a real one, `OPTIMIZE` leaves many files of a good size, and the next question is which of them a query needs to open.

## Clustering puts similar rows together

Delta keeps the minimum and maximum of each column for every file. If a file has customers from 0 to 990, a query for customer 3000 skips it. That only helps when rows are organized. With customers spread at random, every file goes from 0 to 4999, and none can be skipped.

To see this in a small table, set a limit of about 1 MB per file and sort by customer:

```sql
SET spark.databricks.delta.optimize.maxFileSize = 1000000;
OPTIMIZE events ZORDER BY (customer);
```

It makes 5 files. These are the customer ranges in the log:

```text
file 1:    0 to  990
file 2:  985 to 2020
file 3: 2017 to 3026
file 4: 3023 to 4043
file 5: 4039 to 4999
```

![With rows in random order, every file covers all customers and the query reads five files. Sorted by customer, each file covers its own range and the query reads one.](diagram.png)

A query for `customer = 42` needs file 1 and nothing else. One file of five, and in a table with thousands of files the proportion is what makes the difference.

You can check it in the **SQL / DataFrame** tab of the Spark UI. This is the scan step of that query, before and after:

![Two scan steps from the Spark UI. Before, the query reads 100 files and 400,000 rows. After OPTIMIZE and ZORDER, it reads 1 file and 75,116 rows.](spark-ui-files-read.png)

## ZORDER or liquid clustering?

`ZORDER` works, but you have to repeat the columns in every `OPTIMIZE`, and it rewrites a lot. The newer option is **liquid clustering**, where the choice belongs to the table:

```sql
CREATE TABLE events_clustered (id BIGINT, customer INT, amount DOUBLE)
CLUSTER BY (customer);
```

From there, a plain `OPTIMIZE` organizes the data. And if the queries change, so can the columns, without recreating the table:

```sql
ALTER TABLE events_clustered CLUSTER BY (id);
```

The Databricks documentation [recommends it for all new tables](https://docs.databricks.com/aws/en/tables/clustering), with up to four columns. It does not mix with partitions or with `ZORDER` in the same table.

## What about partitions?

If you come from Hive, Glue or Athena, your first instinct is `PARTITIONED BY (day)`. In Delta it is often what creates the small files, because each partition needs at least one file, and a daily partition with 10 MB is a small file by design.

The [Databricks guidance](https://docs.databricks.com/aws/en/tables/partitions) is direct: do not partition tables under 1 TB, prefer clustering, and if you do partition, have at least 1 GB in each partition.

## VACUUM deletes, and it is the dangerous one

After an `OPTIMIZE`, the table gets better and the storage bill gets worse, because the old files are still there. Take a table `ev` with 4 loads of 2 files each and one `OPTIMIZE`: it uses 1 file, and the folder has 9.

```sql
VACUUM ev;
```

The folder still has 9 files. That is on purpose: by default, `VACUUM` keeps everything from the last 7 days. Old readers and time travel need those files.

You can force it, and Delta stops you first:

```text
[DELTA_VACUUM_RETENTION_PERIOD_TOO_SHORT] The specified VACUUM retention
period is too low and may corrupt this Delta table if any writes are in progress.
```

Take the message seriously. With the check off and `RETAIN 0 HOURS`, the folder goes from 9 files to 1, and with them goes the way back to the versions that needed those files. In production, keep the 7 days.

## What to do in practice

**On Databricks, with managed tables in Unity Catalog,** look at predictive optimization first. When it is on, the platform runs `OPTIMIZE` and `VACUUM` by itself, and the documentation recommends turning off your own scheduled `OPTIMIZE`. Your job is to choose good clustering columns.

**On open source Delta,** schedule both. `OPTIMIZE` after the loads, daily for example, and `VACUUM` once a week.

**In both,** fix the source when you can. If a job writes 200 files of 1 MB, calling `coalesce` before the write is cheaper than cleaning up later.

And choose the clustering columns by looking at the `WHERE` of your most common queries, not at the primary key.

How many files does your biggest table have? `DESCRIBE DETAIL` tells you, and the answer can be a surprise.
