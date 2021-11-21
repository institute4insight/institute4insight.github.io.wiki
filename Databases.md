The cluster host several databases for structured and unstructured data. The database servers can be accessed from any process running on the cluster. Use SSH tunnels to temporaryly connect external clients to the databases. Do not use personal login credentials for applications. Any application that connects to databases needs to have its own non-person credentials.

## List of Databases

| Server | Host Name | Port | Type | Access |
|--------|-----------|------|------|--------|
| Postgresql | postgresql-1 | 9999 | SQL | all users |
