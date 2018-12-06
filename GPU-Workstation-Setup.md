# Network Configuration
By default Ubuntu uses the Network-Manger system which allows users to change network configurations. This, of course, is not practical for this setup.
https://askubuntu.com/questions/249944/how-can-i-completely-remove-networkmanager
Edit `/etc/network/interfaces`
```
# interfaces(5) file used by ifup(8) and ifdown(8)
auto lo enp0s31f6
iface lo inet loopback
iface enp0s31f6 inet dhcp
```
Then check `/etc/resolv.conf` and edit if necessary
```
nameserver 127.0.0.53
search gsu.edu
```
Then remove the Network-Manager feature with `apt-get remove --purge network-manager-gnome network-manager`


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
