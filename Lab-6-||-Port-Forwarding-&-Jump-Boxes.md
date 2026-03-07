# Overview
This lab is going to cover the configuration of a Jump box and go over making networks using NAT destination rules. Rw01 has a bit too much information about our internal DMZ network. Specifically, rw01 knows the internal routing of our DMZ and used this information to create a static route from SEC305-WAN to the DMZ. A better alternative is to mask the presence of the DMZ altogether with NAT destination rules. 

## Removing the Static Route from Rw01 
To remove the static route from rw01 the following command can be used:
``` sudo ip route del IPADDRESS ```

## Port Forwarding
We've worked with NAT source rules when dealing with traffic from inside the network going out to the WAN. Now we are going to add a NAT destination rule (a.k.a. port forwarding) so that any port 80 traffic coming to our firewall's WAN/eth0 interface will be forwarded on to web01.
- The destination port refers to the port recieved by eth0 on fw1
- The inbound interface in eth0/WAN
- The address recieved is "translated" and forwarded to web01 port 80

The nat rule can be created using the following commands:
```
configure
set nat destination rule 10 description 'HTTP -> Web01'
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 destination port 80
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address IPADDRESS
set nat destination rule 10 translation port 80
commit
save
```

## The Jump Box
A jump box is a system normally exposing SSH, RDP or a VPN port to a less secure network. It is typically located within a DMZ and is used as an initial access point for remote administration. Once authenticated to the Jump Box, you can leverage its position in the network to pivot to internal systems (so can an attacker). It is regularly used in industry when someone needs network access. The Jump Box needs to be resistant to Bruteforce password attacks and be watched like a hawk. Its access to internal networks should be restricted to what it needs and no more. We are going to deploy one of these to the DMZ for our external web admin to use when administering the web server. Jump needs to be configured with the following characteristics:
- Network: DMZ Network
- IP Address
- Hostname
- Create a named sudo'er account


## Firewalls and SSH
1. Adjust the firewall rules from LAN-to-DMZ such that mgmt01 can ssh into any server on the DMZ.
The firewall rule from LAN-to-DMZ can be adjusted using the following commands:
```
configure
delete firewall ipv4 name LAN-to-DMZ rule 10 destination address
commit
save
set firewall ipv4 name LAN-to-DMZ rule 10 destination address 172.16.50.0/29
commit
save
```

2. Make sure that fw01 is only listening for SSH on the LAN interface and not on all interfaces. 


## Key Generation on Rw01
On Rw01 a dedicated keypair needs to be created to be used for ssh access to jump. When creating the keypair make sure to name it something different than the default and add a comment indicating its purpose. Add a passphrase when prompted. A Key can be generated using the following commands.



## Firewalls and SSH
Now we must adjust the firewall rules from LAN-to-DMZ such that mgmt01 can ssh into any server on the DMZ. As well as making sure that fw01 is only listening for SSH on the LAN interface and not all interfaces. I did this by running the following commands:
```
set service ssh listen-address 172.16.150.2
del service ssh listen-address 0.0.0.0
set nat destination rule 20 description WAN -> JUMP
set nat destination rule 20 destination port 22
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
```

```
set firewall ipv4 name WAN-to-DMZ rule 20 description "SSH from WAN-to-DMZ"
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
```


