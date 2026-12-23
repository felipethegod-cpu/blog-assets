Bronze, silver, gold. Everyone draws the same three boxes. Then you open the editor and ask: do I cast types in bronze? Where do duplicates go away?

A small pipeline with bad data on purpose answers most of it, plus a simple test. Imagine you delete a layer:

Delete gold: can you rebuild it from silver only?
Delete silver: can you rebuild it from bronze, without asking the source again?
Delete bronze: you should be worried.

If an answer surprises you, a rule is in the wrong layer. Full code and outputs here:

{url}

Where do you put your joins, silver or gold?

#Databricks #DataEngineering #Spark
