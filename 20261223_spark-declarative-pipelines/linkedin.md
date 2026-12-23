How much of your biggest DAG exists only to say "this table comes after that one"?

Spark Declarative Pipelines removes that part. You describe each table with a query, in Python or SQL, and Spark finds the order by itself. It was born in Databricks as Delta Live Tables, and it is now part of open source Spark, so you can try it on a laptop.

My favorite part is the dry run: it finds a wrong table name in seconds, before anything runs.

A three-file project, the two traps, and what only Databricks has:

{url}

#Databricks #Spark #DataEngineering
