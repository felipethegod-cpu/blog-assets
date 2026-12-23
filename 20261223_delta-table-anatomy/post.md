---
title: What Is Inside a Delta Table? Open the Folder and Look
description: A Delta table is Parquet files plus a log. We create one, change it, and read the log to see how versions work.
tags:
- databricks
- spark
- dataengineering
- python
series: Databricks from Scratch for AWS Data Engineers
cover_image: cover.png
publish_at: '2027-01-26T09:00:00-03:00'
---

Parquet files cannot be edited. Yet a Delta table, which is made of Parquet files, accepts `UPDATE` and `DELETE`, keeps old versions, and never shows you a half-written job.

There is no magic server behind it. It is a folder with a log, and you can read that log with a text editor. Let's do it.

The outputs in this post come from open source Spark 4.3 and Delta 4.5 on one machine, so you do not need a Databricks account:

```bash
pip install pyspark==4.3.0 delta-spark==4.5.0
```

```python
from delta import configure_spark_with_delta_pip
from pyspark.sql import SparkSession

builder = (
    SparkSession.builder.master("local[2]")
    .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
    .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
)
spark = configure_spark_with_delta_pip(builder).getOrCreate()
```

You also need Java 17 or newer. On Databricks, skip this block: `spark` is ready, and tables are Delta by default.

## Four operations

```python
schema = "id INT, status STRING, amount DOUBLE"

first = spark.createDataFrame([(1, "new", 10.0), (2, "new", 20.0)], schema)
first.coalesce(1).write.format("delta").saveAsTable("orders")

second = spark.createDataFrame([(3, "new", 30.0)], schema)
second.coalesce(1).write.format("delta").mode("append").saveAsTable("orders")

spark.sql("UPDATE orders SET status = 'paid' WHERE id = 1")
spark.sql("DELETE FROM orders WHERE id = 2")
```

The table has two rows now. Look at the folder (names shortened):

```text
spark-warehouse/orders/
├── _delta_log/
│   ├── 00000000000000000000.json   create
│   ├── 00000000000000000001.json   append
│   ├── 00000000000000000002.json   update
│   └── 00000000000000000003.json   delete
├── part-00000-52b2….parquet        rows 1 and 2, as created
├── part-00000-38b7….parquet        row 3
├── part-00000-7350….parquet        rows 1 and 2, after the update
└── part-00000-ea3f….parquet        row 1, after the delete
```

Four operations, four JSON files. And the deleted row is still on disk, in two of the Parquet files.

## Read the log

Each JSON file is a commit. This is the one from the `UPDATE`, with the fields that matter:

```json
{"commitInfo": {"operation": "UPDATE"}}
{"add": {"path": "part-00000-7350….parquet", "size": 965, "stats": "…"}}
{"remove": {"path": "part-00000-52b2….parquet", "size": 999}}
```

There is the trick. Delta did not edit a file. It wrote a **new** file with both rows, one of them changed, and logged two facts: add this file, remove that one.

"Remove" here means *stop reading it*. The file stays where it is.

![On the left, the log with four commits that add and remove files. On the right, four Parquet files on disk: B and D are part of the table, A and C are no longer read but still exist.](diagram.png)

To read the table, Spark goes through the log, collects the files that were added and not removed, and opens only those. Everything else follows from this:

- **No half-written tables.** A job that dies before writing its JSON file leaves some Parquet behind, but no reader ever looks at it.
- **Time travel.** Reading version 1 means reading the log up to file `1.json`.
- **Skipping files.** The `stats` field keeps the minimum and maximum of each column. A query for `id = 3` can ignore a file whose ids go from 1 to 2 without opening it.

## Go back in time

```python
old = spark.read.option("versionAsOf", 1).table("orders")
old.orderBy("id").show()
```

```text
+---+------+------+
| id|status|amount|
+---+------+------+
|  1|   new|  10.0|
|  2|   new|  20.0|
|  3|   new|  30.0|
+---+------+------+
```

`DESCRIBE HISTORY orders` lists every version with its operation and metrics. And if someone ran a bad `DELETE`, this brings the table back:

```sql
RESTORE orders TO VERSION AS OF 1
```

Restoring is one more commit that adds and removes files. It does not erase what happened in between, so you can undo the undo.

## Two mistakes this explains

**Reading the folder as Parquet.** This is the same table, before the restore:

```python
spark.read.parquet("spark-warehouse/orders").count()  # 6
```

![JupyterLab with the orders folder open: one _delta_log folder and four Parquet files. In the notebook, the table has 2 rows, and reading the folder as Parquet returns 6.](folder-and-notebook.png)

Six rows, for a table that has two. Without the log, you read every version at once, and nothing fails. If a Glue crawler or a script treats a Delta folder as plain Parquet, the numbers are wrong in silence.

**Thinking `DELETE` erases data.** The row leaves the table, not the disk. If you delete someone's personal data for legal reasons, it only goes away when `VACUUM` removes the old files, after the retention period. We will get to it later in this series.

## One more thing you get

Try to append a row whose `amount` is text, with an extra column. Delta refuses:

```text
[DELTA_METADATA_MISMATCH] A metadata mismatch was detected
when writing to the Delta table.
```

A Parquet folder would take the file and leave the problem for whoever reads it next month. Here the schema is in the log too, so the write is checked against it. When the change is intended, `.option("mergeSchema", "true")` adds the new column.

## What to remember

A Delta table is Parquet files plus a log that says which of them count. Updates write new files. Old files stay until you clean them up. Versions, safe writes and file skipping all come from that log.

On Databricks some details differ. For example, with deletion vectors, a `DELETE` can mark rows as gone without rewriting the file. The log still tells the story.

Next: using this to load the same data twice without duplicating it, with `MERGE`.

Have you ever opened a `_delta_log` to find out who changed a table?
