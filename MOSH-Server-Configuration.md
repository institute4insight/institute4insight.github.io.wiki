Install [Mosh](https://mosh.org) via `yum` on CentOS-8.

```
# yum install mosh
# firewall-cmd --zone=external --add-port=60000-61000/udp
# firewall-cmd --zone=external --permanent --add-port=60000-61000/udp
```

### Reference
- https://www.vultr.com/docs/how-to-use-mosh-on-centos-7-for-remote-server-administration