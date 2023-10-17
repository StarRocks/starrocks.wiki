### Hi, I am trying to transform snowflake queries to starrocks queries. Do we already have an alternative for [this](https://docs.snowflake.com/en/sql-reference/functions/ratio_to_report) in starrocks or we will have to achieve this manually?

We don’t have ratio to report.  You would have to do it as a udf or do it in app code.  If this is a function you want, create a github issue. 