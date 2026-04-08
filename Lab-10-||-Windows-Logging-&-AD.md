# Overview
The first goal of this lab is to set up AD on our windows system in the MGMT network. This will require installing and configuring AD on the windows system in MGMT. It will also require firewall rules to allow AD to communicate with wks01 in the LAN network. The second goal of the lab is to set up wazuh on some of our windows systems. 


## Setting up AD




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

