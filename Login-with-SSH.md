## SSH & SFTP
The server can be accessed via the Secure Shell protocol for commandline use and file transfer. Popular clients are:

The ssh and scp commands on POSIX systems
File transfer tools like FileZilla (OSX, Windows, Linux) and WinSCP (Windows)
Terminal program PuTTY (Windows)...though, the Jupyter Notebook also provides a terminal
Users may add public keys to their `.ssh/authorized_keys` file. Do not remove the existing keys that are needed to utilize the client nodes.

Read [[how to setup password-less SSH|Password-less SSH Login]].

## Mobile or Spotty Connections
Using SSH can be challenging when the Internet connection drops and the SSH client becomes unresponsive. 
Use the Mobile Shell (MOSH) instead of SSH. Instructions for installation and how to use it are posted at https://mosh.org.

In most cases you can replace `ssh` with `mosh`:
```
$ mosh myusername@arc.insight.gsu.edu
```

***

See [[MOSH Server Configuration]] for server setup.