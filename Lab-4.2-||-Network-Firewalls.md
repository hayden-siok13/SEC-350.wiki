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

### Step 1: WAN and DMZ Firwalls
