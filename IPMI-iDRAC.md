The Intelligent Platform Management Interface (IPMI) is a set of [computer interface](https://en.wikipedia.org/wiki/Interface_(computing)) specifications for an autonomous computer subsystem that provides management and monitoring capabilities independently of the host system's [CPU](https://en.wikipedia.org/wiki/CPU), [firmware](https://en.wikipedia.org/wiki/Firmware) ([BIOS](https://en.wikipedia.org/wiki/BIOS) or [UEFI](https://en.wikipedia.org/wiki/UEFI)) and [operating system](https://en.wikipedia.org/wiki/Operating_system). IPMI defines a set of interfaces used by [system administrators](https://en.wikipedia.org/wiki/System_administrator) for [out-of-band management](https://en.wikipedia.org/wiki/Out-of-band_management) of [computer systems](https://en.wikipedia.org/wiki/Computer_systems) and monitoring of their operation. For example, IPMI provides a way to manage a computer that may be powered off or otherwise unresponsive by using a network connection to the hardware rather than to an [operating system](https://en.wikipedia.org/wiki/Operating_system) or login shell. Another use case may be installing a custom operating system remotely. Without IPMI, installing a custom operating system may require an [administrator](https://en.wikipedia.org/wiki/System_administrator) to be physically present near the computer, insert a [DVD](https://en.wikipedia.org/wiki/DVD) or a [USB flash drive](https://en.wikipedia.org/wiki/USB_flash_drive) containing the OS [installer](https://en.wikipedia.org/wiki/Installation_(computer_programs)#Installer) and complete the installation process using a monitor and a keyboard. Using IPMI, an administrator can mount an [ISO image](https://en.wikipedia.org/wiki/ISO_image), simulate an installer DVD, and perform the installation remotely.[[1]](https://en.wikipedia.org/wiki/Intelligent_Platform_Management_Interface#cite_note-1)


## Install IPMI Tool

https://portal.nutanix.com/page/documents/kbs/details?targetId=kA0600000008db6CAA

```
# ipmitool lan print
# ipmitool lan set 1 ipsrc static
# ipmitool lan set 1 ipaddr x.x.x.x
# ipmitool lan set 1 netmask x.x.x.x 
# ipmitool lan set 1 macaddr xx:xx:xx:xx:xx:xx
# ipmitool lan set 1 defgw ipaddr x.x.x.x
# ipmitool lan set 1 defgw macaddr xx:xx:xx:xx:xx:xx
# ipmitool lan set 1 arp respond on
# ipmitool lan set 1 snmp public
# ipmitool lan set 1 auth ADMIN MD2,MD5,PASSWORD
# ipmitool lan set 1 access on
```

## Configure IPMI

https://www.intel.com/content/www/us/en/support/articles/000055688/server-products.html

```
# ipmitool user list 1
# ipmitool user set password 2 password@123
```



