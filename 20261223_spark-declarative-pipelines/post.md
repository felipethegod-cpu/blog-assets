---
title: 'Spark Declarative Pipelines: Describe the Tables, Skip the Orchestration'
description: Three tables, no DAG and no order of execution. We run a pipeline locally and see what Databricks adds on top.
tags:
- databricks
- spark
- python
- dataengineering
series: Databricks from Scratch for AWS Data Engineers
cover_image: cover.png
publish_at: '2027-02-23T09:00:00-03:00'
---

In the medallion post, the last block of code ran three writes in the right order: bronze, silver, gold. With three tables that is easy. With forty, the order becomes a DAG that someone has to maintain, and a missing dependency becomes a table with yesterday's data.

**Spark Declarative Pipelines** turns that around. You describe each table with a query, and Spark works out the order. It started inside Databricks, where it was called Delta Live Tables, and since version 4.1 it is part of open source Spark. So we can run it on a laptop.

## A project in three files

```bash
pip install "pyspark[pipelines]==4.3.0"
spark-pipelines init --name sales
cd sales
```

You also need Java 17 or newer. `init` creates a folder with examples. Delete them, because we will write our own.

The first file tells Spark where things are, `spark-pipeline.yml`:

```yaml
name: sales
storage: file:///home/me/sales/pipeline-storage
libraries:
  - glob:
      include: transformations/**
```

The second has two tables in Python, `transformations/orders.py`:

```python
from pyspark import pipelines as dp
from pyspark.sql import functions as F


@dp.table
def bronze_orders():
    return (
        spark.readStream.schema("id STRING, country STRING, amount STRING")
        .option("header", True)
        .csv("/home/me/sales/landing")
    )


@dp.table
def silver_orders():
    return (
        spark.readStream.table("bronze_orders")
        .select("id", "country", F.expr("try_cast(amount AS DECIMAL(10, 2))").alias("amount"))
        .where("amount IS NOT NULL")
    )
```

The third is SQL, `transformations/sales.sql`, because you can mix both:

```sql
CREATE MATERIALIZED VIEW gold_sales AS
SELECT country, count(*) AS orders, sum(amount) AS revenue
FROM silver_orders
GROUP BY country;
```

Look at what is missing. There is no `write`, no mode, no checkpoint path and no "run this after that". `spark` is not even imported, since the pipeline provides it.

For data, put one file in `landing/`:

```text
id,country,amount
1,BR,10.00
2,US,20.00
3,BR,abc
```

## Check before you run

```bash
spark-pipelines dry-run
```

This reads the definitions, resolves every table and column, and writes nothing. If you type `bronze_order`, without the last letter, it tells you right away:

```text
Error: [TABLE_OR_VIEW_NOT_FOUND] The table or view
`spark_catalog`.`default`.`bronze_order` cannot be found.
```

An Airflow DAG with the same mistake would be valid, and fail during the night. This command is a good candidate for your CI.

## Run it

```bash
spark-pipelines run
```

```text
Flow spark_catalog.default.bronze_orders is RUNNING.
Flow spark_catalog.default.bronze_orders has COMPLETED.
Flow spark_catalog.default.silver_orders is RUNNING.
Flow spark_catalog.default.silver_orders has COMPLETED.
Flow spark_catalog.default.gold_sales is RUNNING.
Flow spark_catalog.default.gold_sales has COMPLETED.
Run is COMPLETED.
```

Nobody told Spark that gold comes after silver, not even across a Python file and a SQL file. It read the queries and found out.

The result has one order for each country, and the row with `abc` stopped at silver.

## Table or materialized view?

There are two kinds of tables in this example, and the choice matters more than the syntax:

- **Streaming table** (`@dp.table` with `readStream`): processes only what is new since the last run. Good for files and events that arrive and do not change.
- **Materialized view:** the result always matches its query, as if you had calculated it from zero. Good for aggregations and joins.

A simple rule to start: bronze and silver as streaming tables, gold as materialized views.

"Streaming" does not mean a cluster running all day. Here the run processes what is there and stops.

## Two traps

**Do not run actions inside the functions.** `count()`, `collect()`, `toPandas()` and any kind of write are not allowed. Spark calls your function several times to understand the graph, so it should only describe a query.

**The second run needs a real catalog.** On a laptop, with no metastore, running a second time fails with `LOCATION_ALREADY_EXISTS`. The files are on disk, but Spark forgot the tables when it closed. To test again, delete `spark-warehouse` and `pipeline-storage`. On a platform with a permanent catalog, this does not happen, and there you see the incremental part working.

## What Databricks adds

The same idea exists there as **Lakeflow Spark Declarative Pipelines**, with a visual graph, scheduling, and something that the open source guide does not have, **expectations**. They are rules about the data, next to the table:

```python
@dp.table
@dp.expect_or_drop("valid_amount", "amount IS NOT NULL")
def silver_orders():
    ...
```

There are three levels: `expect` records the failures and keeps the row, `expect_or_drop` removes it, and `expect_or_fail` stops the update. The counts are saved for each run, so you do not have to build the table of rejected rows to know how many there were. I took this part from the [documentation](https://docs.databricks.com/aws/en/ldp/expectations), since it does not run in open source Spark.

AWS also joined: Glue 6.0 [runs these pipelines](https://docs.aws.amazon.com/glue/latest/dg/spark-declarative-pipelines.html), with some limits. Materialized views are always calculated from zero, and expectations are not supported.

## Does it replace Airflow?

Not entirely. It replaces the part of the DAG that only exists to put tables in order. You still need something to start the pipeline, call an API before it, or tell another team that it finished.

It is a good choice when most of your work is tables that depend on tables. If each step is a different system, an orchestrator is still the right tool.

How much of your biggest DAG exists only to say "this table comes after that one"?
