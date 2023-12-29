## Monitor the following 
1. Hardware via IPMI
2. Health of hard drives with `smartctl`
3. Available space of hard drives
3. System usage with [MUNIN](https://guide.munin-monitoring.org/en/latest/installation/install.html#installing-munin-from-a-package)


## SMART Disks
Installation:
```
sudo apt install smartmontools
```
Use `sudo smartctl -a /dev/sda -d megaraid,0`

## MUNIN

Installation:
```
sudo apt-get install munin-node
```
on all nodes, and
```
sudo apt-get install munin
```
on the master.


## Summary

| Node | IPMI | Smart | Disk Space | MUNIN |
|------|------|-------|------------|-------|
| Head |      |       |            |       |
| Bucket |      |       |            |       |
| Asterix |      |       |            |       |
| Compute-1 |      |       |            |       |
| Compute-2 |      |       |            |       |
| Compute-3 |      |       |            |       |
| Compute-4 |      |       |            |       |
| Compute-5 |      |       |            |       |
| Compute-6 |      |       |            |       |
| Compute-7 |      |       |            |       |
| Compute-8 |      |       |            |       |
| Compute-9 |      |       |            |       |
| Compute-10 |      |       |            |       |
| Compute-11 |      |       |            |       |
| Compute-12 |      |       |            |       |
| Compute-13 |      |       |            |       |
| Compute-14 |      |       |            |       |
| Compute-15 |      |       |            |       |

