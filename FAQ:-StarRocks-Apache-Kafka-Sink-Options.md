### Does StarRocks has it's own Kafka Connector
Sept 2023 update: StarRocks released a StarRocks Kafka Connector. See https://docs.starrocks.io/en-us/latest/loading/Kafka-connector-starrocks for details.

### Apache Kafka Options
Option 1: Routine Load
Option 2: Kafka Sink

Kafka Sink Options
Option 2A: StarRocks Kafka Connector which uses REST / Stream Load
Option 2B: Aiven JDBC Connector which uses JDBC

### Which is the most kafka native solution and high performance?
StarRocks Kafka Connector

### If you want to load data from Kafka directly with the highest performance?
Routine Load

### Why is the JDBC (Aiven JDBC Connector) option not fast?
JDBC goes through the SQL framework which is hosted on the FE nodes then to the BE nodes.   The REST option goes straight to the BE nodes. 
