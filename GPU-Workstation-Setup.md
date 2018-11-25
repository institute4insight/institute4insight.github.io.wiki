# Auto FS on Ubuntu
`apt install nfs; apt install autofs`
Add to `/etc/auto.master`
```
/home /etc/auto.home
```

Create file `/etc/auto.home`
```
* -rw,intr,soft arc.insight.gsu.edu:/home/&
```

Restart autofs `systemctl restart autofs`

The following ports are used: TCP/UDP 111, TCP 2039, UDP 20048

# NIS
Install NIS via 
```
apt install nis
```
It prompts for the NIS domain. Enter "insight.gsu"

Add line to `/etc/yp.conf`
```
domain insight.gsu server arc.insight.gsu.edu
```

Add `nis` to `/etc/nsswitch.conf`
```
passwd:         compat systemd nis
group:          compat systemd nis
shadow:         compat nis
...
```

Then restart NIS with `systemctl restart nis`

The following the ports are used: TCP/UDP 944

# Python
- `apt install python3-pip`
