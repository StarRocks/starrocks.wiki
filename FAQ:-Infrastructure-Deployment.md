### What is the recommended architecture?

At least 2 FE with proxysql and 3 BE with replication of 3.     If you were to expand more storage, put in more BE nodes in groups of 3, 5 or 7 with replication of 3, 5 or 7.

### Is it possible to assign specific roles for compute nodes? For example I want one compute node to be reserved for real time queries for the users

Not at this time.  Feel free to create an github issue on this request. 

### How do we do database monitoring in StarRocks

We use Prometheus.  The instructions can be found at https://docs.starrocks.io/en-us/latest/administration/Monitor_and_Alert.  If you're using the operator, there are more specific instructions at https://github.com/StarRocks/starrocks-kubernetes-operator/blob/main/doc/integration/integration-prometheus-grafana.md and https://github.com/StarRocks/starrocks-kubernetes-operator/blob/main/doc/integration/integration-with-datadog.md. 

### If the table(s) are all using the default storage volume which is set to be s3 how would it not use CN ? We haven't enabled any BE nodes in this cluster as it was my understanding that you couldn't mix shared-none and shared-data in a cluster.

BE node will be taken as cn in shared data mode. you can use be node for testing.

### How do I know if my query is using CN or BE or both?

Do a profile on the query (https://github.com/StarRocks/starrocks/discussions/29735) and it'll show you if it uses CN or BE or both.

### I have enabled data loading in my cluster using INSERT OVERWRITE, fe pods are behind a AWS NLB. How to debug why the memory of only 1 fe pod is so high. All 3 fe pods are on a single EC2 only :face_with_monocle:

the highest load FE must be the leader one. it takes care of write/update meta operations. FE nodes are running in single-writer-multiple-readers mode. Vertically scale it by setting -Xmx is set correctly.

### I'm using a shared_data mode cluster on EKS and using an hpa on the CN.
while i see the autoscaling working well, i noticed that when a new pod is created, the query that's running on the existing CNs (before the autoscaling started) is not distributed to the new CN
is it something that can be changed? would it be possible that the added resources would be utilized?

the existing running query can't be tuned while new CN nodes are added. new queries can be benefited from the new CN resources. However it will be related to your table design, how many buckets are chosen for the partition. 