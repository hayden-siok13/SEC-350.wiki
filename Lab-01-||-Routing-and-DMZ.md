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
- The first steps taken to set up Rw01 was to change the password for the champuser default account. This was changed by opening the terminal and using the command ``` passwd ```. 
- The next step is to create a new sudo user. In this case the sudo user is for myself so I will name it after myself. This was done using the following commands:

``` sudo adduser hayden ```

``` sudo usermod -aG sudo hayden ```

- Once the new sudo user was created I switched to that account using ``` su hayden ```. 