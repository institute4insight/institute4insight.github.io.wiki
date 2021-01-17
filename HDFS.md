The Hadoop Distributed File System (HDFS) is designed to store very large data sets reliably, and to stream those data sets at high bandwidth to user applications. (Read more at http://www.aosabook.org/en/hdfs.html)

Use the following command to list all available commands
```
hdfs dfs -help
```

**Default HDFS:** `hdfs://compute-14:9000`

Users can store their data files under `/user/$USER` where `$USER` is the login name of the account holder. This is equivalent to the `/home/$USER` directory. By default Spark reads from HDFS, starting with the `/user/$USER` directory if no absolute file-path is given.

Public data files and project specific files are usually stored under `/data`.

**Note:** data files may be kept in HDFS and the local file system under the same path. However, there are separate files and not synced automatically.
 
