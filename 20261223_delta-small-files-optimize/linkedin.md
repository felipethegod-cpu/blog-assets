100 small files. After OPTIMIZE, 1. After sorting by customer, 5, and a query for one customer needs only one of them.

OPTIMIZE, ZORDER, liquid clustering and VACUUM get mixed up all the time, so this post runs them on a small Delta table and counts the files after each step.

Two things worth knowing if you come from Hive or Athena: partitioning by day is often what creates the small files, and a VACUUM right after OPTIMIZE deletes nothing, on purpose.

Commands, outputs and what Databricks already does for you:

{url}

How many files does your biggest table have?

#Databricks #DeltaLake #DataEngineering
