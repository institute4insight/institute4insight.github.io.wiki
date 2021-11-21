The cluster host several databases for structured and unstructured data. The database servers can be accessed from any process running on the cluster. Use [[SSH tunnels|SSH Tunnel]] to **temporarily** connect external clients to the databases. Do not use personal login credentials for applications. Any application that connects to databases needs to have its own [[non-person credentials|Non-person Accounts for Applications]].

## List of Databases

| Server | Host Name | Port | Type | Access |
|--------|-----------|------|------|--------|
| <a href="SQL-Server#posgresql">Postgres</a> | sqlserver-1 | 5432 | SQL | all users |
| [[MariaDB]] | sqlserver-2 | 3306 | SQL | all users |
| [[MongoDB]] | mongodb-1 | 9999 | NoSQL | project specific |
| [[ElasticSearch]] | elastic-1 | 0000 | NoSQL | project specific |
| [[Neo4j]] |gremlin-1 | 0000 | [[Graph\|Graph Database]] | project specific |


