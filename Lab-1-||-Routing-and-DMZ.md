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

## Configuring fw01 for NAT and DNS forwarding

### NAT Forwarding
The following command block will show the commands needed to set up NAT forwarding on fw01:

```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```

To check configurations exit from configure mode and run ``` show nat source rule 10 ```

### DNS Forwarding
The following command block will show the commands for setting up DNS forwarding on fw01:

```
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
```


## Configuring web01
Web01 is a Rocky Web Server that will be placed on the DMZ network with an IP address of 172.16.50.3/29.

 - The first step to configuring web01 is to make sure that the network adapter is set to the the DMZ network before powering on the machine to configure. This step is done in proxmox under the hardware tab. Clicking on the network device and then selecting edit. From the edit page select the desired next work then okay. Now the vm can be started and configured.
- Once the Rocky VM started the first thing done was to create a sudo user. This was done by using the following set of commands: ``` sudo adduser username ``` (where username is replaced with desired username) ``` sudo passwd username ``` (to set the password for the given username) ``` sudo usermod -aG wheel username ``` (to add the given username to the wheel group, giving sudo privilege).
-  The password setting command shown above can also be used to change the password of the default account. 
- The host name can be set using the command ``` sudo hostnamectl set-hostname new-hostname ``` (where new-hostname is replaced with the desired hostname). To verify the host name change the command ``` hostname ``` can be run to display the host name. 
- The following set of commands will walk through setting the IP/Netmask, Gateway, DNS server, and Automatic Connection.

``` nmcli device status ``` To get the interface name

``` sudo nmcli connection modify ens18 ipv4.method manual ``` Sets ens18(replace with own interface) to static configuration

``` sudo nmcli connection modify ens18 ipv4.addresses 172.16.50.3/29 ``` Sets IP address and netmask 

``` sudo nmcli connection modify ens18 ipv4.gateway 172.16.50.2 ``` Sets gateway

``` sudo nmcli connection modify ens18 ipv4.dns "172.16.50.2" ``` Sets DNS servers (for multiple sperate by space)

``` sudo nmcli connection down ens18 && sudo nmcli connection up ens18 ``` To apply changes

``` sudo nmcli connection modify ens18 connection.autoconnect yes ``` To ensure the connection starts on boot

``` ip addr show ens18 ``` to check IP configuration, ``` ip route ``` to check gateway, and ``` cat /etc/resolv.conf ``` to check DNS server(s).

## Configuring log01
The log server is going to be initially put on the DMZ network, and later the server will be placed in a segmented area of the network. 
- The first step to configuring log is the same as web01, going into proxmox and making sure that it is on the DMZ network. 
- Once that was done the system could be started, where the IP address of the system needs to be configured, and the hostname of the system needs to be changed. 
- The IP address was set using the same commands used for web01:
```
sudo nmcli connection modify ens18 ipv4.addresses 172.16.50.5/29
sudo nmcli connection modify ens18 ipv4.gateway 172.16.50.2
sudo nmcli connection modify ens18 ipv4.dns "172.16.50.2"
sudo nmcli connection modify ens18 ipv4.method manual
sudo nmcli connection down ens18 && sudo nmcli connection up ens18
sudo nmcli connection modify ens18 connection.autoconnect yes
```

## Configuring httpd on web01
- To check if httpd(Apache) is installed on the system run ``` dnf list installed httpd ```. If it is not installed there will be an error message: "Error: No matching Packages to list".
- To install httpd ``` sudo dns install httpd ```
- To start the service ``` sudo systemctl start httpd ```
- To enable httpd to start on boot ``` sudo systemctl enable httpd ```
- To verify httpd is running ``` sudo systemctl status httpd ```
- To configure/open HTTP/HTTPS ports:
```
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

## Configuring rsyslog services on log01
Log01 will be receiving syslog traffic from fw01 and web01. The first step in doing this will be to make sure that syslog is installed on log01. This can be check using some of the following commands:
- Check if syslog is running: ``` systemctl status rsyslog ```
- Check if the package is installed: ``` rpm -qa | grep rsyslog ``` or ``` dnf list installed rsyslog ```
- If rsyslog is not installed it can be installed and started using: ``` sudo dnf install rsyslog ``` and ``` sudo systemctl enable --now rsyslog ```

After making sure that rsyslog is installed or downloading it. Traffic for UPD and TCP on port 514 needs to be allowed permanently. This can be done using the following commands:
```
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload
```
Next was to change the /etc/rsyslog.conf file to recieve syslog messages over ports 514 rcp and udp. This is done by uncommenting the lines shown in the screenshot below:

<img width="500" height="181" alt="image" src="https://github.com/user-attachments/assets/972dc950-65ab-46d4-b1ab-9e5104ba5750" />

Note: The lines show just need to be uncommented, no changes need to be made to the text.

Once the configuration file changes were made and saved rsyslog needed to be restarted. This can be done using ``` sudo systemctl restart rsyslog ```

To check if rsyslog is listening to the appropriate ports run ``` netstat -tupan : grep 514 ```

## Configuring Rsyslog Client on Web01
Test if rsyslog is installed and running on web01. If it is not install and start it. Then create the following file /etc/rsyslog.d/sec350.conf and restart rsyslog on web01. The syslog file should look as shown in the following screenshot:

<img width="677" height="36" alt="image" src="https://github.com/user-attachments/assets/285afeab-a452-4ef2-8295-b3430131ffe2" />

The line shown in sec350.conf means:

user=syslog facility

notice=syslog priority

@=UDP, @@ means TCP, for this we are only going to send UDP hence the single @

172.16.50.5 = Remote Syslog Server

Don't forget to restart rsyslog after creating the conf file. 

To test if log01 is properly receiving logs from web01, run the command ``` logger -t test TESTFROMWEB01TOLOG01 ``` on web01. After doing that go to log01 and run the command ``` sudo tail -f /var/log/messages ``` the last line of the tail output will show the TESTFROMWEB01TOLOG01 message if it is successfully receiving logs. 


