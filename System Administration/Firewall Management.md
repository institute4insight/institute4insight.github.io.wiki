The cluster uses [`firewalld`](https://firewalld.org) to manage network access.

## Resources:
- https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-firewalld-on-centos-7#install-and-enable-your-firewall-to-start-at-boot 

## List of common command ##
https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-firewalld-on-centos-7#install-and-enable-your-firewall-to-start-at-boot 

    systemctl status firewalld.service 
    systemctl stop firewalld.service 
    systemctl status firewalld.service 
    firewall-cmd 
    man firewall-cmd 
    firewall-cmd --list-all-zones
    firewall-cmd --zone=trusted --change-interface=enp6s0
    firewall-cmd --get-active-zones
    firewall-cmd --zone=public --permanent --list-services
    firewall-cmd --zone=trusted --permanent --change-interface=enp6s0
    firewall-cmd --zone=public --permanent --list-services
    firewall-cmd --zone=public --permanent --add-service http
    firewall-cmd --zone=public --permanent --add-service https
    firewall-cmd --zone=public --permanent --add-port=8000/tcp
    firewall-cmd --zone=public --permanent --list-ports
    firewall-cmd --zone=public --permanent --list-services
    firewall-cmd --zone=public --list-services
    firewall-cmd --zone=public --add-port=8000/tcp
    firewall-cmd --zone=public  --add-service https
    firewall-cmd --zone=public  --add-service http
    firewall-cmd --reload 


