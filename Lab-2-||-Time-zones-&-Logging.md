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


<img width="642" height="249" alt="image" src="https://github.com/user-attachments/assets/47ea8f6a-af4a-42f3-a367-a32c76422068" />
