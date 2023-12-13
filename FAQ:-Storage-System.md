### Question: Hi, I did some updates/delete on a native table stored on s3. Now number of files is growing after each update/delete operation. How to compact the table ? is there any sql command, or is this done by the engine automatically ?

it's done in the backgroundc.  you can use show `proc '/compactions'`; to check the current compaction tasks.  `show proc '/dbs/<db>/<table>/partitions';` to check the specific table's compaction score, have a gut feeling on how far to reach the final compaction status.

### Question:  sounds like compaction is failing due to not enough memory. Also it keeps failing, making the whole cluster overloaded 

```
mysql> show proc '/compactions';
+-------------------------------------------------------+-------+---------------------+---------------------+---------------------+--------------------------------------------------------------------------------------------------------------------------------------+
| Partition                                             | TxnID | StartTime           | CommitTime          | FinishTime          | Error                                                                                                                                |
+-------------------------------------------------------+-------+---------------------+---------------------+---------------------+--------------------------------------------------------------------------------------------------------------------------------------+
| native_db.internal_ad_master_pk.internal_ad_master_pk | 7     | 2023-10-04 09:49:43 | 2023-10-04 10:14:19 | 2023-10-04 10:14:22 | NULL                                                                                                                                 |
| native_db.internal_ad_master.internal_ad_master       | 1328  | 2023-10-04 13:04:46 | NULL                | 2023-10-04 13:04:46 | Memory of process exceed limit. Compaction Used: 30489509576, Limit: 26750531542. Mem usage has exceed the limit of BE               |
| native_db.internal_ad_master.internal_ad_master       | 1329  | 2023-10-04 13:04:48 | NULL                | 2023-10-04 13:04:48 | Memory of process exceed limit. Compaction Used: 32183245088, Limit: 26750531542. Mem usage has exceed the limit of BE               |
| native_db.internal_ad_master.internal_ad_master       | 1330  | 2023-10-04 13:04:50 | NULL                | 2023-10-04 13:04:51 | Memory of process exceed limit. Compaction Used: 30415119746, Limit: 26750531542. Mem usage has exceed the limit of BE               |
| native_db.internal_ad_master.internal_ad_master       | 1331  | 2023-10-04 13:04:53 | NULL                | 2023-10-04 13:04:53 | Memory of process exceed limit. Compaction Used: 31972355594, Limit: 26750531542. Mem usage has exceed the limit of BE               |
| native_db.internal_ad_master.internal_ad_master       | 1332  | 2023-10-04 13:04:55 | NULL                | 2023-10-04 13:04:55 | Memory of process exceed limit. Compaction Used: 33508518874, Limit: 26750531542. Mem usage has exceed the limit of BE               |
| native_db.internal_ad_master.internal_ad_master       | 1333  | 2023-10-04 13:04:57 | NULL                | 2023-10-04 13:04:57 | Memory of process exceed limit. Compaction Used: 32411659986, Limit: 26750531542. Mem usage has exceed the limit of BE               |
| native_db.internal_ad_master.internal_ad_master       | 1334  | 2023-10-04 13:04:59 | NULL                | 2023-10-04 13:05:00 | Memory of process exceed limit. Compaction Used: 35152971936, Limit: 26465151098. Mem usage has exceed the limit of BE               |
| native_db.internal_ad_master.internal_ad_master       | 1335  | 2023-10-04 13:05:02 | NULL                | 2023-10-04 13:05:10 | Memory of process exceed limit. Compaction Used: 26935626442, Limit: 26750531542. Mem usage has exceed the limit of BE               |
| native_db.internal_ad_master.internal_ad_master       | 1336  | 2023-10-04 13:05:12 | NULL                | 2023-10-04 13:05:13 | Memory of process exceed limit. read and decompress page Used: 26697365096, Limit: 26465151098. Mem usage has exceed the limit of BE |
| native_db.internal_ad_master.internal_ad_master       | 1337  | 2023-10-04 13:05:15 | NULL                | 2023-10-04 13:05:37 | Memory of process exceed limit. Compaction Used: 26853060312, Limit: 26750531542. Mem usage has exceed the limit of BE               |
| native_db.internal_ad_master.internal_ad_master       | 1338  | 2023-10-04 13:05:39 | NULL                | 2023-10-04 13:05:40 | Memory of process exceed limit. Compaction Used: 27171917488, Limit: 26465151098. Mem usage has exceed the limit of BE               |
| native_db.internal_ad_master.internal_ad_master       | 1339  | 2023-10-04 13:05:42 | NULL                | 2023-10-04 13:05:42 | Memory of process exceed limit. Compaction Used: 27465543128, Limit: 26750531542. Mem usage has exceed the limit of BE               |
+-------------------------------------------------------+-------+---------------------+---------------------+---------------------+--------------------------------------------------------------------------------------------------------------------------------------+
13 rows in set (0.03 sec)
```

It does looks like there is an issue.  You can either scale up or you can try to adjust the following configuration on all BE node, decrease the compaction concurrency. `compact_threads = 4`.   you can change it down to 2 or 1, the overall compaction will be slower, but possibly require less mem to complete the task.

### Question: How do force a drop table

```
mysql> drop database native_db FORCE;
Query OK, 0 rows affected (48.85 sec)
```

### When Starrocks is used in shared-data mode, are materialized views created on s3 or in local storage? If on S3, Is there anything that would lock data to specific nodes (e.g. colocation), or is data just loaded and cached on whatever nodes are free?

on remote storage, local storage is just for cache and yes, they are. partition and bucketing model still applies in shared data, however not as strict as the shared nothing mode in some cases.

### What to do when I have a tablet issue like 064 (HY000): capture_consistent_versions error: version not found. tablet_id: 61744, version: 737 tablet_max_version:680 backend:10.100.0.157

The version `680` of tablet 61744 may be compacted. `grep "61744.*680" be/log/be.INFO` in the 10.100.0.157. It can give us a txnid. Then go back to FE. grep txnid fe/log/fe.log on the leader log. It can show some hints.

### Are there any “soft” limits on Starrocks that users should be wary of? Would a cluster struggle to have tens of thousands of tables? Would a table struggle having tens of thousands of columns?

Not really. It is designed to be scalable.
In your post you refer to metadata processes like creating tables. Metadata processes are handled by the FE. Extreme amounts of metadata can increase pressure on FE, but this is not common and usually easy to overcome by increasing the size (memory and cpu) of the FE node.
As a general rule of thumb we try to put the cluster pressure into the BE as much as possible since you can add a node to accommodate pressure.
The best way to prepare for prod at scale is to test your data under prod-like pressure conditions to understand the limits of your cluster.

### Why Starocks colocate join must dependence on colocate group?
https://github.com/StarRocks/starrocks/issues/34830