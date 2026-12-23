---
title: 'Testing PySpark Code: One Session, Small Data, Clear Errors'
description: A shared SparkSession, DataFrames compared the right way, and what to do when Spark cannot serialize your object.
tags:
- spark
- python
- testing
- dataengineering
series: Pragmatic Pytest for Data Engineers
cover_image: cover.png
publish_at: '2027-01-12T09:00:00-03:00'
---

In the first four parts of this series we tested plain Python. Then someone opens the repository with the Spark jobs, and the tests stop there, with the usual reason: "Spark is hard to test".

It is slower to test, that is true. But most of the difficulty comes from jobs that read, transform and write in the same function. Separate that, and a Spark test looks like any other.

The outputs below come from PySpark 4.3 with pytest 9.

## Step 1: a function that only transforms

```python
# transforms.py
from pyspark.sql import DataFrame
from pyspark.sql import functions as F


def net_sales(orders: DataFrame, fee_rate: float) -> DataFrame:
    return (
        orders.where(F.col("status") == "paid")
        .withColumn("net", F.round(F.col("amount") * (1 - fee_rate), 2))
        .select("id", "net")
    )
```

A DataFrame comes in, a DataFrame goes out. No S3 path, no table name, no `getOrCreate()` hidden in the middle. The job that reads and writes becomes three lines around this function, and there is not much left to test in it.

## Step 2: one session for all the tests

Starting Spark is the expensive part, so do it once. This is the best case I know for a fixture with `scope="session"`, which we saw in part 2:

```python
# conftest.py
import pytest
from pyspark.sql import SparkSession


@pytest.fixture(scope="session")
def spark():
    session = (
        SparkSession.builder.master("local[2]")
        .config("spark.sql.shuffle.partitions", "2")
        .config("spark.ui.enabled", "false")
        .getOrCreate()
    )
    yield session
    session.stop()
```

`shuffle.partitions` deserves attention. The default is 200, which means that a `groupBy` with five rows creates up to 200 tasks. Adaptive execution joins many of them, but for tests there is no reason to start there.

How much does the session cost? Pytest tells you with `--durations`:

```text
7.53s setup    test_transforms.py::test_net_sales_keeps_only_paid_orders
3.52s call     test_transforms.py::test_net_sales_keeps_only_paid_orders
0.99s teardown test_transforms.py::test_net_sales_keeps_only_paid_orders
```

More than half of the time is setup. With a session for each test, you would pay for it every time. With one, only the first test does.

## Step 3: compare DataFrames, not lists

Many tests call `collect()` and compare the lists. It works until the order of the rows changes, and in Spark the order is not guaranteed. Since version 3.5, PySpark has a function for this:

```python
# test_transforms.py
from pyspark.testing import assertDataFrameEqual

from transforms import net_sales


def test_net_sales_keeps_only_paid_orders(spark):
    orders = spark.createDataFrame(
        [(1, "paid", 100.0), (2, "cancelled", 50.0), (3, "paid", 10.0)],
        "id INT, status STRING, amount DOUBLE",
    )

    result = net_sales(orders, fee_rate=0.03)

    expected = spark.createDataFrame([(3, 9.7), (1, 97.0)], "id INT, net DOUBLE")
    assertDataFrameEqual(result, expected)
```

I wrote the expected rows in a different order on purpose. The test passes, because the order is ignored unless you ask for it with `checkRowOrder=True`. It also compares the schema, and accepts small differences in decimals.

When something is wrong, the error shows the rows:

![A failed test in the terminal. pytest marks the row with id 1: the actual value is 97.0 and the expected value is 96.0. The row with id 3 matches.](failed-test.png)

You do not need pandas for this. But if your project already has pandas 3 and pyarrow, PySpark 4.3.0 fails here with `ImportError: cannot import name 'DateOffset'`, because it does not fully support pandas 3 yet. In that case, keep `"pandas<3"` until Spark catches up.

Notice the three rows of input. Each one is there for a reason: a paid order, a cancelled one, and another paid one to prove that the filter does not keep only the first. A sample of a thousand production rows tests less than this, and explains nothing to who reads it.

## When Spark cannot serialize your object

Sooner or later you will see this:

```text
PicklingError: Could not serialize object:
TypeError: cannot pickle '_thread.lock' object
```

It happens when a function that runs on the executors uses an object that cannot be sent to them. Clients are the common case, because connections and locks only make sense in the process that created them:

```python
client = RateClient()  # has a lock inside
rdd.map(client.convert).collect()  # fails
```

The solution is to create the object where it is used, once for each partition:

```python
def convert_partition(amounts):
    client = RateClient()
    for amount in amounts:
        yield client.convert(amount)


rdd.mapPartitions(convert_partition).collect()
```

And here is the bonus for testing. `convert_partition` receives an iterator and yields values. It is plain Python:

```python
def test_convert_partition():
    assert list(convert_partition([1.0, 2.0])) == [5.0, 10.0]
```

This test does not use Spark and takes milliseconds. If the function calls a real API, use `@patch` on `RateClient`, as in part 1.

`rdd` does not exist on Databricks serverless compute. There, `mapInPandas` follows the same idea: a function that receives an iterator, creates the client once, and yields the results.

## What I would not test

- **Spark itself.** You do not need to prove that `groupBy` groups.
- **The read and the write, in unit tests.** Leave them to an integration test with its own marker, as in part 4.
- **Performance.** Three rows on a laptop say nothing about a shuffle in the cluster.

Test the rules: the filters, the null cases, the duplicates, the rounding. That is where the wrong numbers come from.

What is the slowest part of your Spark tests today?
