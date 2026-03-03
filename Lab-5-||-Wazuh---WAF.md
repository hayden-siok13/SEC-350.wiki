# Overview
In this lab we are going to augment web01 by adding a web application firewall (WAF). The wazuh agent should currently be able to forward apache error logs. This means a good deal of our work is done for us already. We are then going to run malicious http requests against web01 to see how our WAF performs. This will require us to add software to web01. Currently web01's ability to talk to the WAN and the WANS ability to talk to web01 is restricted. Updating and patching the server is something that must be done from time to time. VyOS itself cannot filter by domain name such as allowing traffic to updates.centos.org. It has to be by IP address or subnet. For this reason, many organizations go to an internal mirror for this purpose. We will use a work around instead. 

## WAN-to-DMZ
If not already present, a new permanent rule to Vyos such that established connections from the DMZ-to-WAN are allowed back through the WAN-to-DMZ firewall. If that rule is not there, then add it. This rule can be added using the following commands:
```
configure
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
commit
save
```


## DMZ-to-WAN
A temporary rule may need to be added for software updates that we either delete, disable or discard when complete. This rule should have the following characteristics.
- Set the rule number to 999 or similar
- Set the action to accept (this will make it wide open)
- Set the source IP address to be the web server

This temporary rule can be added using the commands below:
```
configure
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.3
commit
save
```

Once the install is finished the temporary rule 999 can be deleted using the following commands:
```
configure
delete firewall ipv4 name DMZ-to-WAN rule 999
commit
save
```


## Adding mod_security, the core rule set and php to web01
The following command will install mod_security, the core ruleset associated with this layer 7 firewall and the php necessary to make a webshell work. 

```
sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y
```

Once the installation has worked, make sure to delete, disable or discard rule 999 if you created one. Make sure to commit so that we are locked down once again. 

## Testing ModSecurity