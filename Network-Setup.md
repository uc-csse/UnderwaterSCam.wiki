# Network Setup
The network on the camera rig is designed to remove a lot of the complexity encountered managing communication on our previous underwater systems. This network utilises an unmanaged switch to facilitate a single shared network where all devices can communicate (cameras, computers, and tether).

An unmanaged switch requires that the network management be orchestrated by a computer on the network. To accomplish this a DHCP server is running on the panda board running Ubuntu 18.04 LTS. 

## Network Management
Ubuntu 18.04 has switched from using the ifup/ifdown commands to netplan which uses a yaml configuration. Fortunately this still allows the NIC to be managed by NetworkManager after the system has started opposed to making the NIC unmanaged. Bellow is the configuration for netplan used on the camera rig.

**/etc/netplan/01-network-manager-all.yaml**
```
network:
  ethernets:
    enp2s0:
     dhcp4: false
     addresses: [192.168.20.1/24]
     nameservers:
       addresses: [8.8.8.8,8.8.4.4]
  version: 2
  renderer: NetworkManager
```

Before a DHCP server can be run on the network the existing DHCP client needs to be configured to ignore the interface.

**/etc/dhcp/dhclient.conf**
```
interface "enp2s0" {
}
```

Finally the DNSMASQ server is installed and configured to run on the network. 

**/etc/dnsmasq.conf**
```
#interface=enp2s0

#listen-address=192.168.20.1

bind-interfaces

domain-needed

dhcp-range=192.168.20.10,192.168.20.50,255.255.255.0,24h

#Reserve IPs for cameras
dhcp-host=2C:DD:A3:1B:4A:D5,192.168.20.101
#dhcp-host=XX:XX:XX:XX:XX:XX,192.168.20.102 
```


