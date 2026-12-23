---
title: 'Run It Twice: Idempotent Loads with Delta MERGE'
description: An append duplicates data when a job is retried. MERGE does not, if you handle three details.
tags:
- databricks
- spark
- sql
- dataengineering
series: Databricks from Scratch for AWS Data Engineers
cover_image: cover.png
publish_at: '2027-02-02T09:00:00-03:00'
---

Your job loads the orders of the day. It fails at the last step, the orchestrator retries it, and now every order is there twice.

Nobody did anything wrong. Retries are normal, and so are backfills and the person who clicks "run" again to be sure. The load has to survive them. A load that gives the same result no matter how many times it runs is **idempotent**, and this post is about getting there with Delta Lake.

The outputs come from open source Spark 4.3 and Delta 4.5. The previous post in this series has the local setup. On Databricks, use the code as it is.

## The problem in three lines

```python
batch.write.format("delta").mode("append").saveAsTable("orders_append")
batch.write.format("delta").mode("append").saveAsTable("orders_append")

spark.table("orders_append").count()  # 4, for a batch of 2 rows
```

`append` does exactly what it says. It has no idea that it already saw this batch.

## MERGE: update what exists, insert what doesn't

Start with a table of two orders:

```python
schema = "id INT, status STRING, amount DOUBLE, updated_at STRING"

orders = spark.createDataFrame(
    [(1, "new", 10.0, "2027-01-01"), (2, "new", 20.0, "2027-01-01")], schema
)
orders.write.format("delta").saveAsTable("orders")

batch = spark.createDataFrame(
    [(2, "paid", 20.0, "2027-01-02"), (3, "new", 30.0, "2027-01-02")], schema
)
batch.createOrReplaceTempView("batch")
```

Order 2 was paid, and order 3 is new:

```sql
MERGE INTO orders AS t
USING batch AS s
ON t.id = s.id
WHEN MATCHED AND s.updated_at > t.updated_at THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *
```

```text
+---+------+------+----------+
| id|status|amount|updated_at|
+---+------+------+----------+
|  1|   new|  10.0|2027-01-01|
|  2|  paid|  20.0|2027-01-02|
|  3|   new|  30.0|2027-01-02|
+---+------+------+----------+
```

Now run the same `MERGE` again. This is what it returns:

```text
+-----------------+----------------+----------------+-----------------+
|num_affected_rows|num_updated_rows|num_deleted_rows|num_inserted_rows|
+-----------------+----------------+----------------+-----------------+
|                0|               0|               0|                0|
+-----------------+----------------+----------------+-----------------+
```

Zero rows touched. That is the result you want from a retry.

## Detail 1: the date in the condition

Look at `s.updated_at > t.updated_at`. Without it, the final table would look right in this example, but two things would be worse.

A retry would update every matched row to the same values, and rewriting files costs money. And a late batch would win: reprocess the files of last week, and an order that is already `refunded` goes back to `paid`.

With the condition, only newer data changes the table. Send a December version of order 1, and the merge touches zero rows.

## Detail 2: duplicates inside the batch

This is the one that breaks in production. A batch often brings the same order more than once, because it changed twice during the day:

```text
2, paid,     2027-01-03
2, refunded, 2027-01-04
```

Run the same `MERGE` and it fails:

```text
[DELTA_MULTIPLE_SOURCE_ROW_MATCHING_TARGET_ROW_IN_MERGE] Cannot perform
Merge as multiple source rows matched and attempted to modify the same
target row in the Delta table in possibly conflicting ways.
```

I like this error. Delta could pick one of the two rows and leave you with a table that is right on some days. Instead, it asks you to decide. The decision is usually "the latest one":

```sql
MERGE INTO orders AS t
USING (
  SELECT * FROM batch
  QUALIFY row_number() OVER (PARTITION BY id ORDER BY updated_at DESC) = 1
) AS s
ON t.id = s.id
WHEN MATCHED AND s.updated_at > t.updated_at THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *
```

`QUALIFY` filters by the result of a window function, without another subquery. If `row_number()` is new to you, I wrote about [window functions](https://dev.to/felipe_de_godoy/aggregation-in-group-by-vs-window-functions-using-over-32ap) before.

## Detail 3: a key that is really a key

Everything above trusts `t.id = s.id`. If `id` is not unique for each order, because two systems send the same numbers, for example, the merge mixes them without any error. Use the full key, such as `source_system` and `id`.

And if a row can arrive with a null key, filter it before. `NULL = NULL` is not true in SQL, so those rows never match, and every retry inserts them again.

## When there is no key: replace the day

Logs and events often have no useful key. In that case, make the unit of work bigger: instead of matching rows, replace the whole day.

```python
(
    new_day.write.format("delta")
    .mode("overwrite")
    .option("replaceWhere", "day = '2027-01-05'")
    .saveAsTable("daily_events")
)
```

Only that day is replaced, in one atomic commit, and the other days stay as they were. Run it twice and the table is the same both times. Delta also checks that every row you write matches the condition, so a wrong date in the batch fails instead of landing in the wrong place.

## Which one to use

- **Rows change after they are created, and have a key:** `MERGE`.
- **A full day, or a full partition, arrives at once:** `replaceWhere`.
- **Append** is fine for a raw layer, where duplicates are expected and the next step removes them.

Before you call a pipeline done, run it twice in a row and compare the counts. It is the cheapest test there is, and it finds more than most.

How do you handle retries in your loads: a key, a date, or hope?
