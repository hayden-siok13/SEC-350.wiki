# Overview
The objective of this lab is to start setting up our environments that we will be working with this semester. This lab covers the beginning steps of this, setting up the routing and DMZ. This will include establishing a host on the WAN called rw01 (road warrior 1), configuring a firewall and adding two hosts to our DMZ network. The list of steps to complete this lab are as follows:
Rw01: This is the “road warrior” linux laptop.  A computer that sits outside your organization's network
- Add sudo user
- Configure IP configuration (ip, mask, gateway etc.)
- Configure IP route to direct certain traffic to the organization’s DMZ

Fw01: This is a vyos router/firewall that connects the SEC-350 (ISP), DMZ, and LAN networks
- Add and set adapters in proxmox
- Configure hostname
- Configure ip address configuration per the 3 interfaces
- Set default routing rules
- Set DNS forwarding and forwarding rules
- Set NAT rules

Web01: This is the organization's Rocky web server in the DMZ
- Add user, set password, add to sudo (wheel) group
- Set hostname
- Set ip configuration (static) including Gateway and DNS
- Set firewall rules
- Configure as a web server
- Configure as rsyslog client

Log01: This is the organization’s Rocky log server (in DMZ for now)
- Add user, set password, add to sudo (wheel) group
- Set hostname
- Set ip configuration (static) including Gateway and DNS
- Set firewall rules
- Configure as rsyslog server


# Lab Procedure

## Setting up Rw01
- The first step taken to set up Rw01 was to make sure that VM was on the right network in proxmox. 
- The second step taken to set up Rw01 was to change the password for the champuser default account. This was changed by opening the terminal and using the command ``` passwd ```. 
- The next step is to create a new sudo user. In this case the sudo user is for myself so I will name it after myself. This was done using the following commands:

``` sudo adduser hayden ```

``` sudo usermod -aG sudo hayden ```

- Once the new sudo user was created I switched to that account using ``` su hayden ```. 
- After switching accounts I changed the host name of the system to be Rw01-hayden. This was done using the command ``` sudo hostnamectl set-hostname Rw01-hayden ```. 
- The final step in setting up Rw01 was to configure the IP address. This was configured using the command ``` sudo nmtui ``` to open the network manager GUI. From there the IP address was set to the assigned IP address, the Gateway and DNS server were also set using the assigned IP addresses. 

 ### Issues Faced
- I made a mistake when configuring the IP address and forgot to add the subnet prefix at the end of the IP address in nmtui. Thus when I quit nmtui it set the subnet prefix to /8. To fix this I had to go back in nmtui and set it to the correct subnet prefix. This alone does not solve the issue as simply quitting the network manager does not reset the connection configurations. TO reset the configurations I had to turn the connection off and back on. This was done using the following set of commands:
```
sudo nmcli connection down <connection-name>
sudo nmcli connection up <connection-name>
```

## Configuring Basic Routing on Fw01
The firewall we will be using for these labs is vyOS, which is a fully functional but console based network appliance that is a favorite among networking and security professionals. For this lab it is going to be dealt with as a router, saving firewall functionality for later labs. For this lab the goal will be to join fw01's three network interfaces to the appropriate networks and providing NAT service to clients residing on those networks. 

- The first step for setting up Fw01 is to add two more Network Devices in Proxmox before turning on the firewall. net0 is set to WAN, net1 is set to DMZ, and net2 is set to LAN. 
- After the Network devices were added the firewall can be turned on. The next step is to set the host name. This is done by using the following set of commands:
```
configure
set system host-name fw1-name
commit
save
exit
```
- Once the host name was set exiting back to the login prompt will show the new hostname of the system. Accurate hostnames are very important in security logging and monitoring scenarios. 
- Next is to check and make sure that none of the interfaces are configured with DHCP. To check the interface configurations use the command ``` show interfaces ```. This will show the interfaces and their configurations. Any that say DHCP need to have a delete command run to delete the DHCP configuration. If there is no DHCP configuration then this step can be skipped. 
- After making sure DHCP is not configured on any of the interfaces, descriptions for each interface should be set. These description should be short and tell what each interface is for. The commands to do this are as follows:
```
configure
set interfaces ethernet eht0 description <description>
commit
save
exit
``` 
- Descriptions need to be given for each Interfaces, corresponding to the WAN, DMZ, or LAN network associated with the interface. 
- Now the IP addresses must be set for each interface. The command syntax to do this is ``` set interfaces ethernet ethX address IPADDRESS/MASK ``` where X is the number interface you want to set the IP address for and IPADDRESS is the IP address and /MASK is the subnet mask. 
- Now the Gateway and DNS must be set up and specified. For this lab both and DNS and Gateway are going to be set to the same IP address. The Gateway can be set using the command ``` set protocols static route 0.0.0.0/0 next-hop IPADDRESS ```. The DNS can be set by using the command ``` set system name-server IPADDRESS ```.
- Make sure all configuration commands are run in configure and to commit and save after running the configuration commands. 
