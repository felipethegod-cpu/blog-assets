If you come from Athena, you already have the right habit for BigQuery: read less data, pay less.

The tools are different, though. You partition by one column only, never by text. There are no folders and no crawler. And clustering, which has no direct equivalent in a classic Athena table, only helps if you get the order of the columns right.

I wrote a guide with what maps, what does not, and one option that refuses any query without a date filter, so you get an error instead of a bill.

{url}

Did you move from one to the other? What surprised you?

#GoogleCloud #BigQuery #DataEngineering
