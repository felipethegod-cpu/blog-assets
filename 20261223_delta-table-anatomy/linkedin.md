Parquet files cannot be edited. So how does a Delta table accept UPDATE and DELETE?

Create one, run four operations and open the folder. The answer is a JSON log you can read with a text editor: Delta never changes a file, it writes a new one and logs which files count.

That explains time travel, and also a silent bug. Reading the same folder as plain Parquet returned 6 rows for a table that has 2, with no error at all.

You can follow along on your machine, no Databricks account needed:

{url}

#Databricks #DeltaLake #DataEngineering
