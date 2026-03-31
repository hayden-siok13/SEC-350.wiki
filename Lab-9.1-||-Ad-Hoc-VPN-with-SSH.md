# Overview
This page is going to cover the tasks for lab 9 and the steps taken to complete those tasks. The main goal of this lab is for traveler to traverse an ssh tunnel to jump and then be forwarded to a system of our choice. For this lab the system of choice will be mgmt02. 

## Tasks
- Enable RDP on mgmt02.
- Create a named local administrator account.
- Create the DMZ -> LAN and LAN -> MGMT rules necessary for RDP to connect to mgmt02.
- Research how to invoke an SSH connections from traveler to jump such that RDP connections in that tunnel are redirected to mgmt02.

## Completion Of Each Task
### Enable RDP on mgmt02
RDP can be enable on mgmt02 through two different ways. It can be enabled through the Settings (GUI) using the following steps:
1. Open settings go to _System_ then to _Remote Desktop_
2. Toggle Enable Remote Desktop to On
3. Confirm the prompt

RDP can also be enabled using PowerShell
```powershell

# Enable RDP
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0

# Allow RDP through the firewall
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

# Optional but recommended: Enable Network Level Authentication
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp -Name "UserAuthentication" -Value 1
```

By default, only administrators can connect through RDP. If other users need to be able to connect they can be added using the following.

```powershell

Add-LocalGroupMember -Group "Remote Desktop Users" -Member "username"
```

The default port used for RDP is 3389. If the port needs to be changed  the following can be used to change it.

```powershell

Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name "PortNumber" -Value <port>

# Update firewall rule to match
New-NetFirewallRule -DisplayName "Custom RDP Port" -Direction Inbound -Protocol TCP -LocalPort <port> -Action Allow

# Then restart the Remote Desktop service
Restart-Service -Name "TermService" -Force
```

### Created a Named Local Administrator Account
A named local administrator account can be created through PowerShell using the following commands.

```powershell


