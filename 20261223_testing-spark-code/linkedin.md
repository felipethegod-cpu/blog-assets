"Spark is hard to test" is usually about the job, not about Spark. When one function reads, transforms and writes, there is nothing you can test alone.

This is part 5 of my pytest series, now with PySpark:

- one SparkSession for all the tests, because in a small test more than half of the time was just starting it
- assertDataFrameEqual, so the order of the rows does not break the test
- what to do with "cannot pickle '_thread.lock' object", and why the fix also gives you a test without Spark

{url}

What is the slowest part of your Spark tests?

#PySpark #Python #DataEngineering
