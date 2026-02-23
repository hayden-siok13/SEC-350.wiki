# Overview
In this lab we are going to manage traffic between the LAN, DMZ, WAN, and MGMT networks by implementing Firewall functionality. 

## Task 1 - Configuring fw01

### The First Step
The first thing that needs to be done on fw01 is to create and link firewall zones to interfaces. This can be done using the following commands:
```
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eht0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eht2
commit
save
```

## Task 2 - Creating Default Drop and Log Rules Across Fw01

### Step 1: WAN and DMZ Firewalls
We will create firewalls for WAN to DMZ and DMZ to WAN. Where we will lock them down with a default drop directive, and will log violations of the firewall rules. We will also assign firewalls to the respective direction of communication between zones. 

- Firewalls for WAN and DMZ:
```
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-WAN default-log
commit
save
```

- Assign Firewalls to Zones
```
set firewall zone WAN from DMZ firewall name DMZ-to-WAN
set firewall zone DMZ from WAN firewall name WAN-to-DMZ
commit
save
```

