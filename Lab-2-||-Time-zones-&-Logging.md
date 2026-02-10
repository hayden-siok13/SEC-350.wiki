# Overview
Once issue that can be noted from the first lab is that none of the systems record the time zone within the syslog entries. This makes it challenging to develop cohesive timelines for events that span multiple log sources and multiple times zones. This lab will focus on fixing this as well as adding a few more systems to our environment.

## RW01
TO fix the time zone problem on RW01 a line needs to be commented out of the rsyslog.conf file. By default rsyslog does not use high precision timestamps. To make it use high percision timestamps comment out the line shown in the screenshot below:

<img width="549" height="294" alt="image" src="https://github.com/user-attachments/assets/0b8d982d-6238-4460-87a4-3ec9275e5d75" />

After doing so make sure to restart rsyslog. 

## Web01
The time zone issue for logging also needs to be fixed on  Web01. This is fixed by commenting out a line of the /etc/rsyslog.conf file. Web01 uses an older version of rsyslog meaning that the line that needing to be commented out is different from the screenshot shown above. The line that needs to be commented out on web01 can be seen in the screenshot below:

<img width="642" height="249" alt="image" src="https://github.com/user-attachments/assets/bb3b1544-efca-4719-b2c9-ac3f36dfd636" />

## Log01
As with Rw01 and Web01 the rsyslog.conf file also needs to have a line commented out to fix the time zone issue. Log01 has the same version of rsyslog as Web01. The screenshot below shows the line that needed to be commented out:

<img width="642" height="249" alt="image" src="https://github.com/user-attachments/assets/47ea8f6a-af4a-42f3-a367-a32c76422068" />

## Setting up Mgmt01
Next was to begin setting up the systems that will be on our LAN. The first of these systems to be set up is our xubuntu Mgmt01 system. The first step to setting up the mgmt01 system is to set it to the LAN network in proxmox. Once that was done next was to power on the system and configure the IP address, change default password, create a named administrative user, and install chrome remote desktop. The following list will cover the commands/steps taken to configure mgmt.
1. Placing Mgmt01 on LAN
     - Done by going to the VM in proxmox, going to the hardware page, selecting the Network Device, choosing to edit, and finally selecting the desired LAN network.
2. Giving it an IP address
     - This was done by going to the network manager GUI on the xubuntu system and manually setting the IP address, netmask, and gateway.
3. To change the default password
     - This was done using the command ``` sudo passwd champuser ``` and setting the password to the desired password.
4. Create a named administrative user
     - This was done using the following set of commands:
     ```
     sudo adduser hayden
     sudo usermod -aG sudo hayden
     sudo passwd hayden
     ```

## NAT Rules On Vyos for LAN
Now that we have some systems on our LAN we need to create NAT rules on Vyos to allow for traffic to pass through to the LAN network. These NAT rules can be set using the following set of commands:
```
configure
set nat source rule 20 description "NAT FROM LAN to WAN" 
set nat source rule 20 outbound-interface name tho0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade
commit
save
```

To check the configurations run ```show nat source rule 20```. 

The following commands will cover how to setup DNS forwarding for the LAN network.

```
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
commit
save
```

## Configuring Remote Desktop on MGMT01



