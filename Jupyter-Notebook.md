## Analytics Research Cluster
Connect to your Jupyter Notebooks at https://arc.insight.gsu.edu:8000/
The system run Jupyter-Hub, that provides an individual Jupyter Notebook server for each user. The server and notebooks keep running even after you close your browser. Please, close and halt notebooks after you worked on them. System changes such updates and permissions may not become effective until the personal Jupyter server is restarted.

## (GPU) Workstations
Workstations also support Jupyter Notebooks. However, SSH-tunneling is required to work on notebooks remotely:
1. On the remote host (e.g. gpu05), start the notebook with `jupyter notebook --ip=0.0.0.0 --no-browser --port=129137
2. On your local host, create an SSH-tunnel with `ssh -fNL 129137:localhost:129137 mylogin@gpu05.insight.gsu.edu`
3. Open your web-browser on the local host at `http://localhost:129137`
The port number (here 129137) can be chosen by the user. It has to be greater than 1024 and less than 655536. Many ports are already taken by other applications, therefore, try different numbers if you get an error message.

## Note:
User login is required; access is restricted to the campus network or VPN.