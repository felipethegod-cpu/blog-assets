---
title: 'Databricks for AWS Data Engineers: A Map Before the First Notebook'
description: What each Databricks piece is called, which AWS service you already know does the same job, and how to start for free.
tags:
- databricks
- aws
- dataengineering
- beginners
series: Databricks from Scratch for AWS Data Engineers
cover_image: cover.png
publish_at: '2027-01-19T09:00:00-03:00'
---

I come from AWS: S3, Glue, Athena, Airflow. Now I am learning Databricks, and the hard part at the beginning is not Spark. It is the names: Unity Catalog, Lakeflow, SQL warehouses, Auto Loader, DBUs.

Most of them do a job you already know. This post is a map between the two, and the start of a series where I learn Databricks by building and write down what I find.

## The one idea that changes

On AWS, you assemble a platform. S3 stores, Glue catalogs and runs Spark, Athena queries, Lake Formation controls access, and something else orchestrates.

Databricks sells the assembled version. Your data still sits in object storage, in open formats, but the catalog, compute, SQL, orchestration and permissions come as one product that runs on top of AWS, Google Cloud or Azure.

You trade control over each piece for not having to connect them.

## The map

| You need | On AWS you would use | On Databricks |
| --- | --- | --- |
| Storage | S3 | S3 too (or GCS, or ADLS) |
| Table format | Iceberg, or Parquet folders | Delta Lake by default, Iceberg supported |
| Catalog | Glue Data Catalog | Unity Catalog |
| Permissions | Lake Formation and IAM | Unity Catalog, with `GRANT` in SQL |
| Spark jobs | Glue or EMR | Jobs compute |
| SQL queries | Athena | SQL warehouse |
| New files only | Glue job bookmarks | Auto Loader |
| Orchestration | Step Functions, MWAA (Airflow) | Lakeflow Jobs |
| Declarative ETL | No direct equivalent for years; Glue 6.0 now runs Spark Declarative Pipelines | Lakeflow Spark Declarative Pipelines |

It is a map, not a translation. Two rows deserve a warning.

**Unity Catalog is more than the Glue Data Catalog.** Names have three levels, `catalog.schema.table`, and the same place holds permissions, lineage, files (called volumes) and even models. If you come from Glue, where a name is `database.table`, that extra level is where teams usually separate `dev` from `prod`.

**A SQL warehouse is compute, not storage.** The name confuses people who come from Redshift. It is an engine that you turn on to run SQL, closer to an Athena that you size and pay for while it runs.

## What stays the same

This is the good news. A Spark DataFrame is a Spark DataFrame:

```python
from pyspark.sql import functions as F

paid = spark.table("workspace.default.orders").where(F.col("status") == "paid")
paid.groupBy("country").agg(F.sum("amount").alias("revenue")).show()
```

If you have written Glue jobs, you know this code. What goes away is the wrapper: no `GlueContext`, no `DynamicFrame`, and `spark` already exists in the notebook.

Partition skew, shuffles, small files and bad joins also come with you. A managed platform does not fix a bad join, it only sends the bill in a different unit.

## How the bill works

Databricks charges in **DBUs**, a unit of processing. The price of a DBU depends on what you run: a scheduled job costs less per DBU than an interactive notebook.

The part to understand early is who pays for the machines:

- With **classic compute**, the machines run in your own cloud account. You get two bills, DBUs from Databricks and EC2 from AWS.
- With **serverless**, Databricks runs the machines and the DBU price includes them.

So comparing only the DBU price of the two is misleading. Compare the total for the same job.

## Start without a credit card

Databricks has a **Free Edition**, made for learning. Some limits, taken from the [official list](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations), matter before you plan a project:

- Serverless only. You cannot create your own cluster.
- Python and SQL, but no R or Scala.
- One SQL warehouse, of the smallest size.
- Up to five job tasks running at the same time.
- Outbound internet only to a list of trusted domains, so a notebook that calls any API may fail.
- If you pass the daily quota, compute stops until the next day. Your data stays.
- Learning only: commercial use is not allowed.

After you sign up, a good first hour looks like this:

1. Open **Catalog** and look at the `samples` catalog. It already has tables to query.
2. Create a notebook and run `spark.table("samples.nyctaxi.trips").limit(10).display()`.
3. Save a small aggregation with `.write.saveAsTable("workspace.default.trips_by_day")`.
4. Go back to **Catalog**, open your table, and look at the **History** tab.

That last step is worth the hour. Your table has a history, with versions you can go back to, and you did nothing to get it. Under it there is only Parquet and a folder of JSON files.

That is Delta Lake, and it is the next post: we open the folder and look inside.

If you moved from AWS to Databricks, which name took you the longest to place?
