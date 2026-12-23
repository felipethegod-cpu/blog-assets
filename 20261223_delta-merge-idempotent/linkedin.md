Your job fails at the last step, the orchestrator retries it, and now every order is in the table twice.

Nobody did anything wrong. Retries happen, so the load has to survive them.

Take the same load with append and with Delta MERGE, and run each one twice. Append doubles the rows. The second MERGE touches zero. But MERGE needs three details to be safe, and one of them, duplicates inside the batch, is an error you will meet in production.

The SQL, the outputs, and what to do when your data has no key:

{url}

Do you run your pipelines twice before calling them done?

#Databricks #DeltaLake #DataEngineering
