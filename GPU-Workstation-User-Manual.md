# Access
The IP address and login information will be provided per request.

# Connect
- Login via `ssh`

# Jupyter-Lab
- Login to GPU workstation and start Jypter-lab
```
gpu$ jupyter-lab --no-browser
```

- Create [[SSH Tunnel]] on local computer with
```
my-laptop$ ssh -fNL LOCAL_PORT:localhost:REMOTE_PORT mylogin@gpu-workstation
```
