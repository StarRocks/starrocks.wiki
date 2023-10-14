### Tell me more about the StarRocks' Trino Dialect

As of 3.1 we support query with the trino dialect.

execute
```
set sql_dialect ="trino";
```

### Can you explain what “Trino syntax compatibility” mean? Does it mean the functions in “Trino” are supported in StarRocks? Or, as it describes, only the Trino syntax is supported?

The reason I ask this question is.
I have a table view that is created by Trino with Trino’s function included like below.

```
SELECT JSON_EXTRACT_SCALAR(data_json, '$.question') AS question,
       CAST(date_created AS DATE) as date_created
FROM db.table
```
Does SR plan to support those table views using Trino functions? If not, what is the current suggestion for those use case?

Answer: Yes we plan on supporting the Trino functions in StarRocks. 