# Overview
In this lab the goal is to experiment with a far more modern logging system called Wazuh. We are using this because of the relative ease of installation + functionality. Unlike a traditional syslog client and server, Wazuh allows us to install agents on supported systems. Agents can refine information sent to their SIEM for streamlined analysis. 

## Installation
For a single node installation on Wazuh. We ran the following command on our Wazuh server: ``` curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i ``` (Note: The -i was added to ignore the minimum requirements of 2CPU and 4 GB RAM). Take note of your admin password, put it into a password manager or somewhere safe for now. It is read only and will require modifications to the configuration file to later change it if it is forgotten or lost. Wazuh will take awhile to install + setup. Near the end, you should see something along the lines of " You can access the web interface https://<wazuh-dashboard-ip>

   User: admin

   Password:<a longish random password> This is the password to make a note of!!


## Wazuh/OOSEC Agent on Web01
1. Find the groups screen in Wazuh, create a new group called linux
2. Find the agents screen in Wazuh, Deploy a new agent with the following configuration.
   1. Redhat/CentoS
   2. CentOS 6 or higher (note, it will work on Rocky)
   3. x86_64
   4. 172.16.200.10
   5. Linux
   6. This will give you syntax for a command that you can run on web01 to install the agent, but first ...
   7. Install chkconfig on web01
   8. Then run the Wazuh provided commands on web01
   9. Use the systemctl commands provided by Wazuh to start the Wazuh agent on web01

### Where to Find Groups
The Groups can be found by clicking on Wazuh in the top left of the web page. This will bring up a drop down selection. Select Management to see the Management directory. In the Management directory there is an Administration section. Under the Administration section is where groups can be found. Selecting it will bring up the groups page. A new group can be added by selecting the "Add new group" option on the right hand side of the screen. This will ask for the group name. Give the desired group name and select to save. That will create the new group, with the given name. 

### Creating an Agent
