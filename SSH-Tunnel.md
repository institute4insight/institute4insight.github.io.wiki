SSH tunnels can be used When services like [[SQL-Server]] or the [[Spark UI]] cannot be accessed directly due to firewall rules. For example: accessing the Spark History Server on `compute-14.insight.gsu.edu` that runs on port 18080 requires a tunnel.
Some systems like Hadoop and Spark provide convenient web-interfaces. However, these interfaces pose a security risk if they were exposed to the Internet. The use of SSH tunnels ensures that only authorized users have access. We protect SQL servers in the same way.

**Figure:** Anatomy of the SSH tunnel command
![SSH Tunnel Diagram](imgs/ssh-tunnel-diagram.png)

## Useful SSH Tunnels
<table>
<tr><th>Yarn Manager and Spark UI Proxy</th><td><code>ssh -fNL 8088:compute-14:8088 arc.insight.gsu.edu</code></td></tr>
<tr><th>Spark History Server</th><td><code>ssh -fNL 18080:compute-14:18080 arc.insight.gsu.edu</code></td></tr>
<tr><th>PostgreSQL Server</th><td><code>ssh -fNL 5432:sqlserver-1:5432 arc.insight.gsu.edu</code></td></tr>
</table>

## Utilities for SSH Tunnels

CLI command `ssh` is available on
1. Apple Mac OS
2. Linux and any other UNIX variation
3. Windows Subsystem for Linux https://docs.microsoft.com/en-us/windows/wsl/about
 
Create a simple script that creates SSH tunnels and opens the web-browser:
```
#!/bin/bash
ssh -fNL 8088:compute-14:8088 arc.insight.gsu.edu
ssh -fNL 18080:compute-14:18080 arc.insight.gsu.edu
open http://localhost:8088
open http://localhost:18080
```

Microsoft Windows users can use tools like
1. Putty https://www.putty.org/
2. SmarTTY https://sysprogs.com/SmarTTY/
3. MobaXterm https://mobaxterm.mobatek.net/

## See also:
[[Login-with-SSH]], [[Password-less-SSH-Login]], [[SQL-Server]], [[Apache-Spark]]