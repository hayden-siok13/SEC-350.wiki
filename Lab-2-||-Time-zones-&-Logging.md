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




## Log Organization
Having all of our remote logs stuffed into log01's /var/log/messages or /var/log/secure is not helpful. Remote logs should be segregated and ideally stored on reliable and redundant storage in a manner that supports dealing with discrete event types. We are going to store logs in a directory hierarchy in order to provide this organization. 

First thing we are going to do is to back out of our changes from earlier in the lab to the main /etc/rsyslog.conf file on log01 and make a custom "drop-in" configuration file for sec350. This means re-commenting out the line from earlier. The ones shown in the screenshot below:

<img width="460" height="168" alt="image" src="https://github.com/user-attachments/assets/cf67cd08-c90b-486a-88d8-24a56915ac40" />

After commenting out the lines highlighted above, next is to create a new .conf file in /etc/rsyslog.d. THe contents of the file should match the screenshot below:

<img width="699" height="166" alt="image" src="https://github.com/user-attachments/assets/65558d28-eb84-4655-8356-4e3f404901e4" />

This configuration file will dynamically create and name files based upon hostname, date and process name. Input over udp 514 is associated with the RemoteDevice ruleset, which in turn uses the dynamic template configuration called suido"DynFile". 

Once the file has been created restart the rsyslog service on log01 and repeat the tests from the first logging lab using logger on web01. The log created for the test should be found in /var/log/remote-rsyslog/.


## Logging Authorization Events on Web01
This section will cover the modifying of the rsyslog client configuration on web01, so that authentication events are forwarded to our log server. To do this the sec350.conf file made earlier needs to be edited to add the following line:

``` authpriv.* @172.16.50.5 ```

After making this configuration change, rsyslog needs to be restarted on web01. 

## Logging Authorization Events on fw01
Now we are going to adjust the VyOS configuration to send authentication messages from fw01 to log01. VyOS does produce a lot of seemingly innocuous authentication messages which we are going to have to deal with at some point. To send authentication messages from fw01 to log01 use the following set of commands:
```
configure
set system rsyslog remote 172.16.50.5 facility authpriv level info
commit
save
```

### How to create a user on VyOS
The following set of commands will cover the steps to creating a user in VyOS
```
configure
set system login user <username> authentication plaintext-password <password>
set system login user <username> level <privilege level>
commit
save
```

The privilege level's that can be assigned to a user are _admin_(gives full access) or _operator_(limited access). 

### How to change a password on VyOS
The following set of commands will cover the steps needed to configure/change a password for a user.
```
configure
set system login user <username> authentication plaintext-password <new_password>
commit
save
```

### SSH Key Authentication
For better security, you can use SSH keys instead of a password. THe process to setting up key authentication is shown below:

```
configure
set system login user <username> authentication public-keys mykey type ssh-rsa
set system login user <username> authentication public-keys mykey key 'generated-key'
commit
save
```

