# Overview
In this lab the goal is to experiment with a far more modern logging system called Wazuh. We are using this because of the relative ease of installation + functionality. Unlike a traditional syslog client and server, Wazuh allows us to install agents on supported systems. Agents can refine information sent to their SIEM for streamlined analysis. 

## Installation
For a single node installation on Wazuh. We ran the following command on our Wazuh server: ``` curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i ``` (Note: The -i was added to ignore the minimum requirements of 2CPU and 4 GB RAM). Take note of your admin password, put it into a password manager or somewhere safe for now. It is read only and will require modifications to the configuration file to later change it if it is forgotten or lost. Wazuh will take awhile to install + setup. Near the end, you should see something along the lines of " You can access the web interface https://<wazuh-dashboard-ip>

   User: admin

   Password:<a longish random password> This is the password to make a note of!!


## 
