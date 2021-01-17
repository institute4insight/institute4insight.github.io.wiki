The Hadoop Distributed File System (HDFS) is designed to store very large data sets reliably, and to stream those data sets at high bandwidth to user applications. (Read more at http://www.aosabook.org/en/hdfs.html)

Use the following command to list all available commands
```
hdfs dfs -help
```

**Default HDFS:** `hdfs://compute-14:9000`

## Directory Structure
Users can store their data files under `/user/$USER` where `$USER` is the login name of the account holder. This is equivalent to the `/home/$USER` directory. By default Spark reads from HDFS, starting with the `/user/$USER` directory if no absolute file-path is given.

Public data files and project specific files are usually stored under `/data`.

![Directory Structure on File Systems](imgs/file-system-diagram1.png)

**Note:** data files may be kept in HDFS and the local file system under the same path. However, there are separate files and not synced automatically.
 
## Difference between Local and Hadoop File Systems
The two file systems are present shared among all nodes in the cluster. However, there are a number of significant differences:

- The *Local* file system is available to all applications. Python and other programming languages support native read and write operations on this file system. Even though the file system is shared, it appears as a local hard-drive on the compute node.
- The *Local* file system resides on the Network File System (NFS) server `arc-files.insight.gsu.edu`
- The *Hadoop* file system (HDFS) resides in a distrubuted fashion on all nodes in the cluster. Data files are usually stored in hundreds of smaller partitions and replicated across the nodes. This allows parallel access to the files and reduced network latency.
- Use HDFS for Apache Spark and Hadoop MapReduce applications.
- Data might reside on both file system: on the local file-system for archiving, on HDFS for processing.

![File System Architecture](imgs/file-system-diagram2b.png)
Figure: Architecture comparison of local file system (on NFS) and HDFS


