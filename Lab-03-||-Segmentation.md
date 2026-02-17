# Overview
For this lab our goal is to segment our network by adding a new firewall and a new network (mgmt). We will also retire out log01 server, and replace it with a new server on the mgmt network. 

## Configuring wks01
The first steps of this lab are to set up and configure the wks01 windows system. The things that need to be done to wks01 are to configure the network settings, create a named user and add it to the hosts local administrators group, and change the hostname. These can all be done following the list below:
- Network Configuration Steps:
  1. Network & Internet Settings > Change Adapter Options > Ethernet > Properties > Internet Protocol Version 4 (double click or select configure) > Set IPv4 address & DNS
- Creating a Named User:
  1. ```powershell
     New-LocalUser -Name "USERNAME" -Password (ConvertTo-SecureString "Passwword" -AsPlainText -Force) 
     ```

  2. Optional additions to the command above:
```powershell
-FullName "Full Name" -Description "Description" 
```

- Adding User to the Administrators Group:
  1. ```powershell
     Add-LocalGroupMember -Group "Administrators" -Member "Username"
     ```

- Changing The Hostname
  1. ```powershell
     Rename-Computer -NewName "New-Hostname" 
     ```

## Nat Rules For MGMT
NAT rules need to be created on the firewall to allow the MGMT network be able to access the WAN and other networks in our environment. These NAT rules can be set using the following set of commands:
```
configure
set nat source rule 30 description "NAT FROM MGMT to WAN" 
set nat source rule 30 outbound-interface name eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
commit
save
```

## Configuring fw-mgmt
To start off the configurations for the mgmt firewall, a network device needs to be added in the hardware section of proxmox. After adding the second network device, the network assignments need to be changed. The first one needs to be set to the LAN and the second one needs to be set to MGMT. Once that is done the system can be powered on and logged into. From there configure the firewall's hostname with interface descriptions and interface addresses. 