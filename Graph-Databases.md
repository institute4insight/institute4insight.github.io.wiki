## Apache Jena RDF Database
The [Apache Jena](https://jena.apache.org/index.html) with a SPARQL end-point [Fuseki](https://jena.apache.org/documentation/fuseki2/index.html).

### Access
1. Web-UI: first establish a [[SSH Tunnel]] to the RDF server, then open the UI in your local browser. See instructions below.
2. Connect to the RDF database via REST API endpoint

### SSH Tunnel
You can find a general overview on page [[SSH Tunnel]].
Fuseki runs on the internal node `compute-10`, listening to port 3030. Perform the steps corresponding to your operating system to establish a tunnel to the endpoint:

#### Linux and mac OS
1. In your terminal enter: `ssh -fNL 5050:compute-10:3030 MYLOGIN@arc.insight.gsu.edu` whereby MYLOGIN is your login name.
2. Point your local web browser to `http://localhost:5050`
3. Your endpoint URL starts with `http://localhost:5050/...`
You may use any local port number other than 5050 (including 3030 if you don't run a local version Fuseki on your desktop or laptop) 

#### Windows
1. Establish SSH tunnel with local port 5050 and remote host and port `compute-10:3030` using any of the tools outlined on page [[SSH Tunnel]].
2. Point your local web browser to `http://localhost:5050`
3. Your endpoint URL starts with `http://localhost:5050/...`
You may use any local port number other than 5050 (including 3030 if you don't run a local version Fuseki on your desktop or laptop) 


### Graph Visualization with Gephi
[Gephi](https://gephi.org) is a popular desktop software for interactive graph visualization and analysis. It comes with a plugin that connects to the RDF database. You need to install Gephi on you local computer and establish a SSH tunnel to query the RDF database.

### System Installation Notes
The Jena-Fuseki server runs on an internal compute node (compute-10). The runtime `fuseki.service` is managed by `systemd`.

Persistent databases are stored in `/tau/fuseki/data`.

In order to allow `systemd` to manage the Fuseki server set to the following SE-Linux permissions:
```
# semanage fcontext -a -t bin_t /tau/fuseki/apache-jena-fuseki-4.3.2/fuseki-server
# chcon -Rv -u system_u -t bin_t /tau/fuseki/apache-jena-fuseki-4.3.2/fuseki-server
# restorecon -Fv /tau/fuseki/apache-jena-fuseki-4.3.2/fuseki-server
```