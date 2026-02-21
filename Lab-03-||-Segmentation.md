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
- To set the hostname: 
```
configure
set system host-name <hostname>
commit
save
exit
```
- To set interface descriptions:
```
configure
set interface ethernet eth0 description <description>
commit
save
exit
```
- To assign IP addresses to each interface:
```
configure
set interface ethernet ethX address IPADDRESS/MASK
commit
save
exit
```
- To set the Gateway:
```
configure
set protocols static route 0.0.0.0/0 next-hop IPADDRESS
commit
save
exit
```
- To set the DNS:
```
configure
set system name-server IPADDRESS
commit
save
exit
```
- To set DNS Forwarding:
```
configure
set service dns forwarding listen-address IPADDRESS
set service dns forwarding allow-from IPADDRESS/MASK
commit
save
exit
```

## Configuring mgmt02
The next step in the lab is to configure the mgmt02 system. This is a windows server that will be put on the MGMT network. This system needs to have its network settings configured, a named administrative user added, and the host named changed. 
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

## RIP on fw01 and fw-mgmt
Rather than double NAT from MGMT to LAN and LAN to WAN we will implement RIP which will greatly simplify the routing from MGMT to LAN. It will also increase our visibility for sensors outside of the MGMT network. 
- Fw01: To enable RIP on eth2(LAN) and advertise the DMZ network
``` 
set protocols rip interface eth2
#share routes to the DMZ
set protocols rip network IPADDRESS
```

- fw-mgmt: To enable RIP on eht0(LAN)  and advertise the MGMT network
```
set protocols rip interface eht0
#share routes to the management network
set protocols rip network '172.16.200.0/28'
```

## Configuring Wazuh Server
Wazuh is an ubuntu server. It will be configured on the MGMT network. Note, it may take awhile to boot due to it looking for a non-existent dhcp server. The configuring that needs to be done on this server is to set the network information(this server uses netplan), add a sudoer user, and to change the hostname.
- Network Configuration Steps
  1. Edit the netplan config file found at /etc/netplan/50-cloud-init.yaml
  2. The file should be configured as follows(note: indentation matters):
``` yaml
network:
  version: 2
  ethernets:
    eth0:               # Replace with your interface name
      dhcp4: false
      addresses:
        - 192.168.1.100/24           # Replace with your static IP and subnet mask
      nameservers:
        addresses:
          - 8.8.8.8              # Replace with your DNS address
      routes:
        - to: default
          via: 192.168.1.1      # Replace with your gateway IP
```
  3. To apply the changes run ``` sudo netplan apply ```
- Creating a sudoer user:
  1. Create user using ``` sudo adduser username ```
  2. Grant sudo privileges using ``` sudo usermod -aG sudo username ```
- Changing hostname:
  1. Change the hostname using ``` sudo hostnamectl set-hostname newhostname ```

## Updating Client Logging Configurations
fw01 and web01 now have stale syslog configurations due to log01's decommission. Remove those log forwarding messages from the VyOS syslog configuration and the web01 client configuration. In labs to come wazuh agents will forwards specific messages(instead of all of them). 
- On web01, remove your syslog dropin configuration from /etc/rsyslog.d
   1. This was deleted using ``` sudo rm /etc/rsyslog.d/sec350.conf ```
- On fw01, delete syslog host 172.16.50.5 setting from configuration
   - Pro Tip: Not sure of Vyos syntax? You can Tab Complete syntax elements(reducing syntax errors), and Double Tab to display available syntax elements. 
      1. To remove the host setting configuration use:
         ```
         configure
         delete system syslog remote 172.16.50.5
         commit
         save
         ```

## Firewall Configurations for fw01 and fw-mgmt
- Fw01:
``` 
set interfaces ethernet eth0 address '10.0.17.128/24'
set interfaces ethernet eht0 description 'SEC350-WAN'
set interfaces ethernet eht0 offload gro
set interfaces ethernet eth0 offload gso
set interfaces ethernet eth0 offload sg
set interfaces ethernet eth0 offload tso
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'Hayden-DMZ'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'Hayden-LAN'
set nat source rule 10 description 'NAT FROM DMZ to WAN'
set nat source rule 10 outbound-interface name 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'
set nat source rule 20 description 'NAT FROM LAN to WAN`
set nat source rule 20 outbound-interface name 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'
set nat source rule 30 description 'NAT FROM MGMT to WAN'
set nat source rule 30 outbound-interface name 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
set protocols rip interface eht2
set protocols rip network '172.16.50.0/29'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding system
set system host-name 'fw1-hayden'
set system name-server '10.0.17.2'
set system option reboot-on-upgrade-failure '5'
set system syslog facility all level 'info'
set system syslog local facility local7 level 'debug'
```

- Fw-mgmt:
```
set interfaces ethernet eth0 address '172.16.150.3/24'
set interfaces ethernet eth0 description 'LAN'
set interfaces ethernet eht0 offload gro
set interfaces ethernet eth0 offload gso
set interfaces ethernet eth0 offload sg
set interfaces ethernet eth0 offload tso
set interfaces ethernet eth1 address '172.16.200.2/28'
set interfaces ethernet eth1 description 'MGMT'
set protocols rip interface eth0
set protocols rip network '172.16.200.0/28'
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.150.3'
set service dns forwarding listen-address '172.16.200.2'
set service dns forwarding system
set system host-name 'fw-mgmt-hayden'
set system name-server '172.16.150.2'
set system option reboot-on-upgrade-failure '5'
set system syslog local facility all level 'info'
set system syslog local facility local7 level 'debug'
```

## Network Diagram
<img width="450" height="544" alt="image" src="https://github.com/user-attachments/assets/9b17a5c7-78f3-4900-b305-e83615b1ea26" />
