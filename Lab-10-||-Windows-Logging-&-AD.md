# Overview
The first goal of this lab is to set up AD on our windows system in the MGMT network. This will require installing and configuring AD on the windows system in MGMT. It will also require firewall rules to allow AD to communicate with wks01 in the LAN network. The second goal of the lab is to set up wazuh on some of our windows systems. 


## Setting up AD
On mgmt02 AD and DNS need to be installed and configured through Server Manager. 



## Creating Firewall Rules
Ports needed for AD:
- DNS 53 TCP/UDP
- Kerberos 88 TCP/UDP
- LDAP SSL 636 TCP
- SMB/CIFS 445 TCP
- RPC Endpoint Mapper 135 TCP/UDP
- Global Catalog 3268/3269 TCP
- Kerberos Password Change 464 TCP/UDP
- Dynamic RPC Ports 49152-65535 TCP

### Creating Port Groups
Since there are a lot of ports that need to be opened for AD and DNS to work properly it is easier to first create port groups to use in the firewall rules. Port groups will save on the number of individual firewall rules that need to be made. The following commands will cover creating port groups. 

```
# DNS
set firewall group port-group AD-DNS port 53

# Kerberos
set firewall group port-group AD-KERBEROS port 88
set firewall group port-group AD-KERBEROS port 464

# LDAP
set firewall group port-group AD-LDAP port 389
set firewall group port-group AD-LDAP port 636
set firewall group port-group AD-LDAP port 3268
set firewall group port-group AD-LDAP port 3269

# SMB and RPC
set firewall group port-group AD-SMB-RPC port 135
set firewall group port-group AD-SMB-RPC port 445

# Dynamic RPC
set firewall group group-port AD-DYNAMIC-RPC port 49152-65535

# NTP
set firewall group port-group AD-NTP port 123
```

### Creating Firewall Rules
Once the port groups are creating it is now time to create the firewall rules. The commands below show how to create the firewall rules necessary for AD and DNS traffic. These commands use the port groups. 

```
# DNS
set firewall ipv4 name LAN-to-MGMT rule 40 description "DNS"
set firewall ipv4 name LAN-to-MGMT rule 40 action accept
set firewall ipv4 name LAN-to-MGMT rule 40 destination group port-group AD-DNS
set firewall ipv4 name LAN-to-MGMT rule 40 protocol tcp_udp

# Kerberos
set firewall ipv4 name LAN-to-MGMT rule 50 description "Kerberos"
set firewall ipv4 name LAN-to-MGMT rule 50 action accept
set firewall ipv4 name LAN-to-MGMT rule 50 destination group port-group AD-KERBEROS
set firewall ipv4 name LAN-to-MGMT rule 50 protocol tcp_udp

# LDAP
set firewall ipv4 name LAN-to-MGMT rule 60 description "LDAP"
set firewall ipv4 name LAN-to-MGMT rule 60 action accept
set firewall ipv4 name LAN-to-MGMT rule 60 destination group port-group AD-LDAP
set firewall ipv4 name LAN-to-MGMT rule 60 protocol tcp_udp

# SMB and RPC
set firewall ipv4 name LAN-to-MGMT rule 70 description "SMB and RPC"
set firewall ipv4 name LAN-to-MGMT rule 70 action accept
set firewall ipv4 name LAN-to-MGMT rule 70 destination group port-group AD-SMB-RPC
set firewall ipv4 name LAN-to-MGMT rule 70 protocol tcp

# Dynamic RPC high ports
set firewall ipv4 name LAN-to-MGMT rule 80 description "Dynamic RPC high ports"
set firewall ipv4 name LAN-to-MGMT rule 80 action accept
set firewall ipv4 name LAN-to-MGMT rule 80 destination group port-group AD-DYNAMIC-RPC
set firewall ipv4 name LAN-to-MGMT rule 80 protocol tcp


# NTP
set firewall ipv4 name LAN-to-MGMT rule 90 description "NTP"
set firewall ipv4 name LAN-to-MGMT rule 90 action accept
set firewall ipv4 name LAN-to-MGMT rule 90 destination group port-group AD-NTP
set firewall ipv4 name LAN-to-MGMT rule 90 protocol udp

```

## Domain Joining Wks01
After the firewall has been configured and AD/DNS are running on mgmt02 Wks01 needs to be joined to the domain. 

``` powershell
Add-Computer -DomainName "siok.local" -Credential (Get-Credential) -Restart
```

