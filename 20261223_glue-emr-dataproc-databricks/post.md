---
title: 'Glue, EMR, Dataproc or Databricks: Where Should Your Spark Job Run?'
description: Four ways to run the same Spark code. What each one manages for you, how it charges, and four questions to choose.
tags:
- aws
- googlecloud
- databricks
- dataengineering
series: Data Platforms on AWS and Google Cloud
cover_image: cover.png
publish_at: '2027-03-02T09:00:00-03:00'
---

The same PySpark script can run on Glue, EMR, Dataproc or Databricks with few changes. So the choice is not about Spark. It is about who takes care of the machines, how you pay, and how much of a platform you get around the job.

This is the comparison I would give to someone who starts a new project and hears four product names in the first meeting.

A note on names first. Google now calls Dataproc **Managed Service for Apache Spark**, and put the clusters and the serverless option under that name. Most people, and most job descriptions, still say Dataproc, so I will too.

## The short version

| | You manage | You pay for | Fits well when |
| --- | --- | --- | --- |
| **AWS Glue** | The script | DPU-hours while the job runs | Simple ETL on S3, few people, no wish to see a cluster |
| **Amazon EMR** | The cluster, or only the job in EMR Serverless | Instances plus an EMR fee, or resources used in Serverless | Heavy or unusual Spark, Hive or Trino, full control |
| **Dataproc** | The cluster, or only the job in serverless | Machines plus a fee per vCPU, or DCU-hours in serverless | Data on Google Cloud, moving Hadoop to the cloud |
| **Databricks** | Notebooks, jobs and tables | DBUs, plus the machines if you use classic compute | Many people on the same data: engineering, SQL and ML |

## AWS Glue: the job and nothing else

You give it a script and a number of workers, and it runs. There is no cluster to patch and nothing running at night. The Data Catalog comes with it, and Athena and EMR use the same catalog.

The price of simplicity is control. You choose from a list of worker types, and libraries go in through job parameters. Debugging is also slower than in a notebook connected to a cluster, although interactive sessions help.

**Choose it** when most of your work is moving and cleaning data on S3.

## Amazon EMR: Spark with the hood open

EMR gives you the machines. You choose the instance types, mix Spot and On-Demand, install what you need at startup, and run other engines such as Hive and Trino beside Spark. For large jobs that run many hours every day, that control can turn into a real saving.

It also turns into work. Someone has to choose sizes, follow versions, and make sure that clusters shut down.

**EMR Serverless** is the middle ground: you submit the job, AWS sizes it, and you pay for the vCPU, memory and storage used. If you want EMR only for Spark, look at Serverless first.

**Choose it** when Glue became a limit, or you already have people who know how to run clusters.

## Dataproc: the Google Cloud answer

The idea is close to EMR, with two options:

- **Clusters** on Compute Engine. You pay for the machines and a small fee for each vCPU, for as long as the cluster is up. The recommended pattern is a cluster for each job, deleted at the end.
- **Serverless.** You submit the job and pay for the time it runs, measured in DCUs, by the second.

Before you choose either one, ask another question: do you need Spark at all? On Google Cloud, a lot of what we do with Spark on AWS is a SQL query in **BigQuery**, with no job to operate. Spark makes sense when the logic does not fit in SQL, when the code already exists, or when you want to stay in open formats.

**Choose it** when your data is on Google Cloud and SQL is not enough.

## Databricks: a platform, not a place to run a job

Databricks runs on AWS, Google Cloud and Azure. You get Spark, and also a catalog with permissions, SQL warehouses, orchestration, notebooks and tools for ML, all looking at the same tables.

If you only need to run one script per day, that is a lot of product. The value shows up with more people: analysts, engineers and data scientists on the same data, with one place to say who can see what.

On cost, be careful with quick comparisons. With classic compute you pay DBUs to Databricks and the machines to your cloud. With serverless, the machines are inside the DBU price. Compare the total cost of a job, never only the unit.

**Choose it** when the problem is several teams working together, not one pipeline.

## Four questions to decide

**1. Where is the data today?** Moving data between clouds costs money and time. If everything is on S3, Dataproc has to be very good to be worth it.

**2. Who will operate it?** If the answer is "me, on Friday afternoon", start with something serverless.

**3. How long do the jobs run?** Short jobs and irregular hours favor serverless, because you do not pay for waiting. Large jobs that run all day favor clusters that you size.

**4. Who else will use the data?** One pipeline with one table at the end needs a job runner. Five teams need a platform.

## Keep the door open

Whatever you choose, some habits make it cheap to change your mind:

- **Write plain Spark.** Keep `GlueContext`, `dbutils` and similar in the file that starts the job, and the transformations in functions that receive and return DataFrames.
- **Use an open table format,** such as Delta or Iceberg, on your own storage.
- **Test locally.** If the logic runs on your machine with a few rows, it does not depend on the vendor.

The products and how each one charges come from the official pages, as of December 2026. Prices and names change, as Dataproc has just shown, so confirm the numbers for your region before you decide: [Glue](https://aws.amazon.com/glue/pricing/), [EMR](https://aws.amazon.com/emr/pricing/), [Google Cloud](https://cloud.google.com/products/managed-service-for-apache-spark), [Databricks](https://www.databricks.com/product/pricing).

Which one do you use, and what would make you change?
