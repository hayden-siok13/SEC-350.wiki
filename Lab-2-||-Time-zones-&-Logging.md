# Overview
Once issue that can be noted from the first lab is that none of the systems record the time zone within the syslog entries. This makes it challenging to develop cohesive timelines for events that span multiple log sources and multiple times zones. This lab will focus on fixing this as well as adding a few more systems to our environment.

## RW01
TO fix the time zone problem on RW01 a line needs to be commented out of the rsyslog.conf file. By default rsyslog does not use high precision timestamps. To make it use high percision timestamps comment out the line shown in the screenshot below:

<img width="549" height="294" alt="image" src="https://github.com/user-attachments/assets/0b8d982d-6238-4460-87a4-3ec9275e5d75" />

After doing so make sure to restart rsyslog. 

## Web01
The time zone issue for logging also needs to be fixed on  Web01. This is fixed by commenting out a line of the /etc/rsyslog.conf file. Web01 uses an older version of rsyslog meaning that the line that needing to be commented out is different from the screenshot shown above. The line that needs to be commented out on web01 can be seen in the screenshot below:

<img width="642" height="249" alt="image" src="https://github.com/user-attachments/assets/bb3b1544-efca-4719-b2c9-ac3f36dfd636" />

## Log01
As with Rw01 and Web01 the rsyslog.conf file also needs to have a line commented out to fix the time zone issue. Log01 has the same version of rsyslog as Web01. The screenshot below shows the line that needed to be commented out:

<img width="642" height="249" alt="image" src="https://github.com/user-attachments/assets/47ea8f6a-af4a-42f3-a367-a32c76422068" />

## Setting up Mgmt01
Next was to begin setting up the systems that will be on our LAN. The first of these systems to be set up is our xubuntu Mgmt01 system. The first step to setting up the mgmt01 system is to set it to the LAN network in proxmox. Once that was done next was to power on the system and configure the IP address, change default password, create a named administrative user, and install chrome remote desktop. 