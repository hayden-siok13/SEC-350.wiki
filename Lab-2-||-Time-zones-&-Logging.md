# Overview
Once issue that can be noted from the first lab is that none of the systems record the time zone within the syslog entries. This makes it challenging to develop cohesive timelines for events that span multiple log sources and multiple times zones. This lab will focus on fixing this as well as adding a few more systems to our environment.

## RW01
TO fix the time zone problem on RW01 a line needs to be commented out of the rsyslog.conf file. By default rsyslog does not use high precision timestamps. To make it use high percision timestamps comment out the line shown in the screenshot below:

<img width="549" height="294" alt="image" src="https://github.com/user-attachments/assets/0b8d982d-6238-4460-87a4-3ec9275e5d75" />

After doing so make sure to restart rsyslog. 

