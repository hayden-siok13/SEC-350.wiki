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

# Create the user
New-LocalUser -Name "username" -Password (ConvertTo-SecureString "password" -AsPlainText -Force) -FullName "user's name" -Description "account description eg. Local Admin Account"

# Add to the Local Administrators Group
Add-LocalGroupMember -Group "Administrators" -Member "username"
```

To verify that the user was created and added to the correct group use the following.

```powershell

#Confirm user exists
Get-LocalUser -Name "username"

# Confirm they're in the Administrators group
Get-LocalGroupMember -Group "Administrators"
```

### Creating Firewall Rules for RDP
On edge01: DMZ -> LAN

```
set firewall ipv4 name DMZ-to-LAN rule 20 description 'Allow RDP from Jump to mgmt02'
set firewall ipv4 name DMZ-to-LAN rule 20 action accept
set firewall ipv4 name DMZ-to-LAN rule 20 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 20 source address <jump_ip>
set firewall ipv4 name DMZ-to-LAN rule 20 destination address <mgmt02_ip>
set firewall ipv4 name DMZ-to-LAN rule 20 destination port 3389
```

On fw-mgmt: LAN -> MGMT

```
set firewall ipv4 name LAN-to-MGMT rule 30 description 'Allow RDP from jump to mgmt02'
set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 30 source address <jump_ip>
set firewall ipv4 name LAN-to-MGMT rule 30 destination address <mgmt02_ip>
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 3389
```

### Invoking a SSH connection that RDP connections in the tunnel are redirected
The command that I used in PowerShell to invoke the the ssh connection to jump such that the RDP connection would be tunneled to mgmt02 was as follows.

```powershell

ssh -N -L 127.0.0.1:3390:172.16.200.11:3389 -i C:\Users\hayden-adm\.ssh\id_ed25519 hayden-jump@10.0.17.128
```

After running that command and entering the passphrase. I opened Remote Desktop and for the computer name I entered localhost:3390. This then prompted me for login credentials and I logged in with mgmt02's login credentials. After doing so the Remote Desktop Connection was established and I was successfully into mgmt02 through an ssh tunnel. 