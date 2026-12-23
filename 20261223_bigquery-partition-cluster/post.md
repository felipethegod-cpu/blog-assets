---
title: BigQuery Partitioning and Clustering for People Who Come from Athena
description: What maps from S3 partitions, what does not, and the settings that stop a query from scanning the whole table.
tags:
- googlecloud
- bigquery
- sql
- dataengineering
series: Data Platforms on AWS and Google Cloud
cover_image: cover.png
publish_at: null
---

With Athena, you learn quickly that you pay for the data you scan. So you create folders by date on S3, save the files as Parquet, and always filter by the partition.

BigQuery on-demand charges by data scanned too, and most of those habits still work. But the tools are different, and one of them, clustering, does not have a direct equivalent in a classic Athena table. This is what changes.

## The table

```sql
CREATE TABLE sales.orders
PARTITION BY order_date
CLUSTER BY country, customer_id
OPTIONS (require_partition_filter = TRUE)
AS SELECT * FROM sales.orders_raw;
```

There are no folders here, no `MSCK REPAIR TABLE` and no crawler. BigQuery creates the partitions when the data arrives. Let's go through it line by line.

## PARTITION BY: one column, with rules

`order_date` is a `DATE`, so each day becomes a partition. If your column is a `TIMESTAMP`, you choose the size:

```sql
PARTITION BY TIMESTAMP_TRUNC(created_at, DAY)
```

It can be by hour, day, month or year. You can also partition by ranges of an integer, or by the time when the data arrived.

Three differences from Athena:

- **Only one column.** The `year/month/day` structure with three columns does not exist, and you do not need it. One date column does the job.
- **No text columns.** You cannot partition by `country`. That is what clustering is for.
- **A limit of 10,000 partitions** in each table. By day, that is about 27 years. By hour, a little more than one year, so think twice before using hours.

## CLUSTER BY: order inside the partition

Clustering keeps rows with similar values close to each other, in blocks. When you filter by a clustered column, BigQuery skips the blocks that cannot have that value.

If you know Parquet, it is the idea of row group statistics, with one big difference: BigQuery keeps the table organized by itself, in the background, at no cost to your queries.

You can use up to four columns, and **the order matters**. With `CLUSTER BY country, customer_id`:

- a filter by `country` helps
- a filter by `country` and `customer_id` helps more
- a filter by `customer_id` alone does not get the full benefit

It works like a phone book. It is organized by last name and then by first name, and searching only by first name does not help much. So put first the column that appears in most of your filters.

## require_partition_filter: the seat belt

With this option, a query without a filter on the partition column does not run. BigQuery returns an error instead of a bill.

For large tables that many people use, I would turn it on from the first day. It is one line now, and a hard conversation later, when there are forty dashboards without a filter. You can add it to an existing partitioned table:

```sql
ALTER TABLE sales.orders SET OPTIONS (require_partition_filter = TRUE);
```

## Know the cost before you run

A dry run tells you how many bytes the query will read, without running it and without charging:

```bash
bq query --use_legacy_sql=false --dry_run \
'SELECT country, SUM(amount) AS revenue
 FROM sales.orders
 WHERE order_date BETWEEN "2027-01-01" AND "2027-01-07"
   AND country = "BR"
 GROUP BY country'
```

There is a detail that causes confusion. The estimate knows about **partitions**, but it cannot calculate the effect of **clustering** before running. In a clustered table, the dry run shows the maximum, and the real number is often lower. Look at the bytes billed after the query to see what clustering saved.

You can also set a ceiling, and the query fails without cost if it would go over:

```bash
bq query --use_legacy_sql=false --maximum_bytes_billed=10000000000 '...'
```

## Two habits to leave behind

**`LIMIT` does not make it cheaper.** On a table without clustering, `SELECT * FROM orders LIMIT 10` reads the whole table and gives you ten rows. To look at the data, use the **Preview** tab in the console, which is free.

**`SELECT *` is still expensive.** BigQuery stores data by column, like Parquet, and charges for the columns you use. Choosing three columns out of fifty is usually a bigger saving than anything else in this post.

## Partition, cluster or both?

The BigQuery documentation gives good numbers for this:

- **Small partitions? Only cluster.** If partitions would have less than about 10 GB on average, prefer clustering.
- **Tables under 64 MB:** neither one makes a visible difference.
- **Both** when partitions are large, when you need to know the cost before running, or when you want to delete old data by partition.

That last one is easy to forget and very useful:

```sql
ALTER TABLE sales.orders SET OPTIONS (partition_expiration_days = 730);
```

Partitions older than two years disappear by themselves. On S3, you would do it with a lifecycle rule and then clean the catalog. Be careful, though: it also applies to the partitions that already exist, so check the dates before you run it.

One last thing. All of this is about the on-demand price, which charges for bytes. If your company pays for capacity (slots), reading less data does not change the bill directly. It frees slots, and queries finish sooner.

The details are in the official pages about [partitioned](https://docs.cloud.google.com/bigquery/docs/partitioned-tables) and [clustered](https://docs.cloud.google.com/bigquery/docs/clustered-tables) tables.

Did you move from Athena to BigQuery, or the other way? What surprised you?
