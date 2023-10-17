### What is the recommended architecture?

At least 2 FE with proxysql and 3 BE with replication of 3.     If you were to expand more storage, put in more BE nodes in groups of 3, 5 or 7 with replication of 3, 5 or 7.

### Is it possible to assign specific roles for compute nodes? For example I want one compute node to be reserved for real time queries for the users

Not at this time.  Feel free to create an github issue on this request. 