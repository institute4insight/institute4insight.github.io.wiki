# Ubuntu LTS 22.04

*This page is about setting up GPU workstations. Visit [[GPU Workstation User Manual]] to learn how to work on them.*

Install Ubuntu LTS 22.04 server version from USB drive

## CUDA
### Workstations with Nvidia Quadro P600
- Nvidia Quadro P600 cards require CUDA driver 535 (higher versions are not compatible)
- Install head-less with 
```
sudo apt install --no-install-recommends nvidia-cuda-toolkit nvidia-headless-535 nvidia-utils-535
```
- The installation adds the default `noveau` driver to the `modprobe` blacklist. Reboot workstation to load new driver
- Test `nvidia-smi` 

### GPU Server gpu-01.insight.gsu.edu
- Server with 4x Nvidia L40 cards
- Follow Nvidia's driver download page <https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=22.04&target_type=deb_network>
```
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt-get update
sudo apt-get -y install cuda-toolkit-12-3
# Driver install (open kernel flavor)
sudo apt-get install -y nvidia-kernel-open-545
sudo apt-get install -y cuda-drivers-545
```

## Pytorch
- Install `pip` with `sudo apt install python3-pip`
- Install "venv" with `sudo apt install python3.10-venv`
- Install Pytorch with locally (for now)

```
python3 -m venv cuda_pytorch
. cuda_pytorch/bin/activate

# for older Quadro cards:
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu117 

# for L40 server
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121 
```
- Reference: <https://stackoverflow.com/questions/70340812/how-to-install-pytorch-with-cuda-support-with-pip-in-visual-studio>

## Docker
- Installation https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04
- Discussion which to install `docker-ce` from [Docker.com](https://www.docker.com) or Ubuntu's own version `docker.io` here: https://stackoverflow.com/questions/45023363/what-is-docker-io-in-relation-to-docker-ce-and-docker-ee-now-called-mirantis-k

### Nvidia Container Runtime
- Configuration of docker containers with CUDA https://docs.docker.com/config/containers/resource_constraints/
- Install 'nvidia-container-runtime' https://nvidia.github.io/nvidia-container-runtime/

```
curl -s -L https://nvidia.github.io/nvidia-container-runtime/gpgkey | \
  sudo apt-key add -
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-container-runtime/$distribution/nvidia-container-runtime.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-runtime.list
sudo apt-get update
```

### Podman
- Install podman containerization
- Configure podman storage for non-rooted users `/etc/containers/storage.conf` ([original file](https://github.com/containers/podman/blob/main/vendor/github.com/containers/storage/storage.conf)) 

Need to deal with SELinux
```
# mkdir -p /staging/containers/storage
### semanage fcontext -a -e /var/lib/containers/storage /staging/containers/storage
### restorecon -R -v /staging/containers/storage
```

## Create Logical Volumes
- [How to use LVM to manage storage devices](https://www.digitalocean.com/community/tutorials/how-to-use-lvm-to-manage-storage-devices-on-ubuntu-18-04)
- [LVM manual page](https://manpages.ubuntu.com/manpages/xenial/man8/lvm.8.html)


### Create staging disks

```
# pvcreate /dev/nvme1n1 /dev/nvme2n1
  Physical volume "/dev/nvme1n1" successfully created.
  Physical volume "/dev/nvme2n1" successfully created.
# vgcreate staging-vg  /dev/nvme1n1 /dev/nvme2n1
  Volume group "staging-vg" successfully created
# lvcreate --type striped -i 2 -l 100%FREE -n staging-vol staging-vg
  Using default stripesize 64.00 KiB.
  Logical volume "staging-vol" created.
# mkfs.xfs /dev/mapper/staging--vg-staging--vol 
meta-data=/dev/mapper/staging--vg-staging--vol isize=512    agcount=32, agsize=58605232 blks
         =                       sectsz=4096  attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=0 inobtcount=0
data     =                       bsize=4096   blocks=1875367424, imaxpct=5
         =                       sunit=16     swidth=32 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=521728, version=2
         =                       sectsz=4096  sunit=1 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
Discarding blocks...Done.
# mkdir /staging
# mount /dev/mapper/staging--vg-staging--vol /staging
```



## Kubernetes
- Instructions on installing Kubernetes on Ubuntu Linux





<!----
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
---->


