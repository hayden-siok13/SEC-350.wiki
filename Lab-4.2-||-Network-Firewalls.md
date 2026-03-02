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

### Step 2: Allow http Inbound
Now we need to allow http traffic from the WAN to the DMZ intended for web01 using the following syntax.
```
configure
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
commit
save
```

### Step 3: Allowing Established Connections Back Out Again
Now that we have allowed connections in to web01, they need to be let back out so that web01 can be accessed. To do this we will be creating another firewall rule. The firewall rule will this time be on the DMZ-to-WAN firewall and will be set to number 1. For our environments we will reserve number 1 for two conditions. The first is to allow established connections back out again. The second would be to have an open rule where all connections are allowed. In such cases this would typically be the only rule on such a firewall. The syntax for setting this firewall rule is as follows.
```
configure
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 protocol all
set firewall ipv4 name DMZ-to-WAN rule 1 state established
commit
save
```


### Step 4: DMZ and LAN Traffic Firewalls
Continuing our firewalling, next we are going to create default firewalls for LAN and DMZ and link them to zone policies. This can be done by using the following commands.
- Firewalls for LAN and DMZ:
```
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name LAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-LAN default-log
commit
save
```
- Assigning Firewalls to Zones
```
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
commit
save
```

### Step 5: Wazuh
To allow the Wazuh agent on web01 to send logs and reports back to the Wazuh server DMZ to LAN and LAN to DMZ firewalls need to be configured. This can be done with the following steps:

- Create the Firewalls & Link to Zone Policies:
```
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name LAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name DMZ-to-LAN default-log
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
commit
save
```

- Creating Firewall Rules to Allow 1514,1515 TCP through the DMZ-to-LAN firewall. Rules also need to be made to allow established connections back through. This can be done using the following:
```
set firewall ipv4 name DMZ-to-LAN rule 10 description "agent to wazuh"
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp

set firewall ipv4 name DMZ-to-LAN rule 1 description "allow connections back out"
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established

set firewall ipv4 name LAN-to-DMZ rule 1 description "allow connections back out"
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
```

### Step 6: Configure LAN-to-WAN Firewall
This step is the creation a firewall from LAN to WAN. This firewall will only have one rule allowing LAN clients to initiate WAN connections. This firewall can be created with the following commands:
```
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log
set firewall zone WAN from LAN firewall name LAN-to-WAN
set firewall ipv4 name LAN-to-WAN rule 1 action accept
```

### Step 7: Configure WAN-to-LAN Firewall
Now a firewall must be created for WAN-to-LAN. This can be done using the following commands:
```
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log
set firewall zone LAN from WAN firewall name WAN-to-LAN
set firewall ipv4 name WAN-to-LAN rule 1 description "allow connections back out"
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 state related enable
set firewall ipv4 name WAN-to-LAN rule 1 state established
```

### Step 8: Configure LAN-to-DMZ Firewall
Now configuration need to be made to allow systems on the LAN to be able to reach the web server on DMZ. Firewall configurations will need to be made to allow this connection, and another firewall ruleset will need to be created to allow mgmt01 on LAN to be able to ssh into any system on DMZ. These firewalls and rules can be created using the following commands:

- To Allow Connection to the Web01 Server:
```
set firewall ipv4 name LAN-to-DMZ rule 10 description "Allow 80/tcp from LAN to Web01"
set firewall ipv4 name LAN-to-DMZ rule 10 action accept
set firewall ipv4 name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 10 protocol tcp
commit
save
```

- To Allow SSH:
```
set firewall ipv4 name LAN-to-DMZ rule 20 description "Allow 22/tcp from mgmt01 to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.0/29
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
```


## Fw-mgmt Configurations

### The First Step
The first thing that needs to be done on fw-mgmt is to create and link firewall zones to interfaces. This can be done using the following set of commands:
```
set firewall zone LAN
set firewall zone MGMT
set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1
commit
save
```

### The Second Step
The next step is to create default drop rules and Log rules across fw-mgmt. To do this we will create LAN to MGMT and MGMT to LAN firewalls. These will be locked down with a default lock directive, and will log violations of the firewall rules. 

- Firewalls for LAN and MGMT:
```
set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name LAN-to-MGMT default-log
set firewall ipv4 name MGMT-to-LAN default-log
commit
save
```

- Assign Firewalls to Zones
```
set firewall zone LAN from MGMT firewall name MGMT-to-LAN
set firewall zone MGMT from LAN firewall name LAN-to-MGMT
commit
save
```

## The Third Step
The next step is to configure firewall rules between LAN and MGMT. The needed functions for each firewall rules are as follows.

### LAN-to-MGMT
The LAN-to-MGMT firewall needs to allow:
- 1514,1515/tcp from LAN to Wash
- 443/tcp from mgmt01 on LAN to wazuh
- 22/tcp from mgmt01 on LAN to wazu
- established traffic back through the related firewall

The firewall requirements listed above can be configured using the following commands:
```
set firewall ipv4 name LAN-to-MGMT rule 10 description "agent to wazuh server"
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514,1515
set firewall ipv4 name LAN-to-MGMT rule 10 protocol TCP

set firewall ipv4 name LAN-to-MGMT rule 20 description "MGMT to WAZUH ports 443 and 22"
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443,22
set firewall ipv4 name LAN-to-MGMT rule 20 protocol TCP
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10

set firewall ipv4 name LAN-to-MGMT rule 1 description "allow connections back out"
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established
```



### MGMT-to-LAN
The MGMT-to-LAN firewall needs to allow:
- MGMT to initiate any connection to the LAN
- MGMT to initiate any connection to the DMZ
- established traffic back again

The firewall requirements listed above can be configured using the following commands:
```
set firewall ipv4 name MGMT-to-LAN rule 10 description "MGMT to LAN"
set firewall ipv4 name MGMT-to-LAN rule 10 action accept
set firewall ipv4 name MGMT-to-LAN rule 10 destination address 172.16.150.0/24

set firewall ipv4 name MGMT-to-LAN rule 20 description "MGMT to DMZ"
set firewall ipv4 name MGMT-to-LAN rule 20 action accept
set firewall ipv4 name MGMT-to-LAN rule destination address 172.16.50.0/29

set firewall ipv4 name MGMT-to-LAN rule 1 description "allow connections back out"
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule state established
```

