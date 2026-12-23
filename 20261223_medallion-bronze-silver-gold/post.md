---
title: 'Bronze, Silver, Gold: What Actually Belongs in Each Layer'
description: 'A small medallion pipeline in PySpark, with one test: if you delete silver, can you rebuild it?'
tags:
- databricks
- spark
- python
- dataengineering
series: Databricks from Scratch for AWS Data Engineers
cover_image: cover.png
publish_at: '2027-02-09T09:00:00-03:00'
---

Everyone draws the medallion architecture the same way: three boxes, bronze, silver and gold, with arrows between them. The questions start when you open the editor. Do I cast types in bronze? Where do duplicates go away? Is a join silver or gold?

A small pipeline answers most of them. It has two CSV files, a few problems on purpose, and three functions. The outputs come from open source Spark 4.3 and Delta 4.5. In a Databricks notebook, only the folder path changes.

## The data

```text
# landing/orders_1.csv
id,country,amount,updated_at
1,BR,10.00,2027-01-05 08:00:00
2, us,20.00,2027-01-05 09:00:00
3,BR,abc,2027-01-05 09:30:00

# landing/orders_2.csv
id,country,amount,updated_at
1,BR,15.00,2027-01-05 10:00:00
```

There is a badly written country, an amount that is not a number, and an order that comes back later with a new value. A normal Tuesday.

## Bronze: what arrived

```python
from pyspark.sql import DataFrame, Window
from pyspark.sql import functions as F


def to_bronze(raw: DataFrame) -> DataFrame:
    """Keep every field as text, and note where the row came from."""
    return raw.select(
        "*",
        F.col("_metadata.file_name").alias("source_file"),
        F.current_timestamp().alias("ingested_at"),
    )
```

```text
+---+-------+------+-------------------+------------+
| id|country|amount|         updated_at| source_file|
+---+-------+------+-------------------+------------+
|  1|     BR| 10.00|2027-01-05 08:00:00|orders_1.csv|
|  2|     us| 20.00|2027-01-05 09:00:00|orders_1.csv|
|  3|     BR|   abc|2027-01-05 09:30:00|orders_1.csv|
|  1|     BR| 15.00|2027-01-05 10:00:00|orders_2.csv|
+---+-------+------+-------------------+------------+
```

No casts, no filters, no fixes. The `abc` is there, and it should be. If bronze rejects it, you lose the proof of what the source sent, and you will need that proof when you open a ticket with the team that owns it.

The only thing bronze adds is context: which file, and when.

## Silver: what is true

```python
def to_silver(bronze: DataFrame) -> DataFrame:
    """Typed, valid orders: one row per order, the latest version."""
    typed = bronze.select(
        F.expr("try_cast(id AS INT)").alias("id"),
        F.lower(F.trim("country")).alias("country"),
        F.expr("try_cast(amount AS DECIMAL(10, 2))").alias("amount"),
        F.expr("try_cast(updated_at AS TIMESTAMP)").alias("updated_at"),
    )
    latest = Window.partitionBy("id").orderBy(F.col("updated_at").desc())
    return (
        typed.where("id IS NOT NULL AND amount IS NOT NULL")
        .withColumn("position", F.row_number().over(latest))
        .where("position = 1")
        .drop("position")
    )
```

```text
+---+-------+------+-------------------+
| id|country|amount|         updated_at|
+---+-------+------+-------------------+
|  1|     br| 15.00|2027-01-05 10:00:00|
|  2|     us| 20.00|2027-01-05 09:00:00|
+---+-------+------+-------------------+
```

Types, clean text, one row for each order. Silver still has **one row per real thing**. If you are summing here, you went too far, because the next team will want the detail that you threw away.

The `try_cast` is there for a reason. Since Spark 4.0, a normal `CAST` of `abc` to a number stops the job with an error, where Spark 3 returned null by default. `try_cast` gives you the null, and then you decide what to do with it.

## Do not lose the rejected rows

Order 3 disappeared from silver. That is correct, as long as somebody can see it:

```python
rejected = spark.table("bronze_orders").where(
    "try_cast(amount AS DECIMAL(10, 2)) IS NULL"
)
rejected.select("id", "amount", "source_file").show()
```

```text
+---+------+------------+
| id|amount| source_file|
+---+------+------------+
|  3|   abc|orders_1.csv|
+---+------+------------+
```

Save it in a table and alert when it grows. A filter that nobody watches is how a pipeline loses sales in silence.

## Gold: what somebody asked

```python
def to_gold(silver: DataFrame) -> DataFrame:
    """Sales per country and day."""
    return silver.groupBy("country", F.to_date("updated_at").alias("day")).agg(
        F.count("*").alias("orders"), F.sum("amount").alias("revenue")
    )
```

```text
+-------+----------+------+-------+
|country|       day|orders|revenue|
+-------+----------+------+-------+
|     br|2027-01-05|     1|  15.00|
|     us|2027-01-05|     1|  20.00|
+-------+----------+------+-------+
```

Each gold table answers a question from someone with a name. If you cannot say who reads it, it may not need to exist. And here you can have several versions of the same data, because finance and marketing rarely want the same cut.

## Putting it together

```python
raw = spark.read.option("header", True).csv("landing")

to_bronze(raw).write.mode("overwrite").saveAsTable("bronze_orders")
to_silver(spark.table("bronze_orders")).write.mode("overwrite").saveAsTable("silver_orders")
to_gold(spark.table("silver_orders")).write.mode("overwrite").saveAsTable("gold_sales")
```

(Outside Databricks, add `.format("delta")` before each `.mode`.)

I overwrite everything to keep the example short. In a real pipeline, bronze appends only the new files, and silver uses a `MERGE`, as in the previous post, so that a retry does not duplicate rows.

Notice that the functions receive a DataFrame and return a DataFrame. They do not read or write. That is what lets you test the rules of silver with four rows and no storage at all.

## A test for your layers

When you are not sure where something goes, imagine that you delete a layer:

- **Delete gold.** Can you rebuild it from silver only? If not, there is a rule hidden in gold that belongs in silver.
- **Delete silver.** Can you rebuild it from bronze, without asking the source again? If not, bronze is throwing something away.
- **Delete bronze.** You should be worried. It is the only layer you cannot recreate.

Databricks itself says the pattern is a [recommendation, not a requirement](https://docs.databricks.com/aws/en/lakehouse/medallion.html). A small project may be fine with two layers. What you want to keep is the separation between what arrived, what is true, and what somebody asked.

Where do you put your joins, silver or gold?
