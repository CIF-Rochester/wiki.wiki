Desktop1 is a preliminary attempt at providing a suite of licensed or windows specific software to students on campus. It is a Windows Server 2022 VM configured to accept up to 10 concurrent remote connections.

# Hardware

Component | Specs
--- | ---
CPU | N/A
Cores/Threads | 8/8
RAM | 16 GB
Storage | 200 GB
RAID | N/A
IPs | `***.***.220.10`
GPU | None
OS | Windows Server 2022

# Setup

## Initial Install
 
The installation process for Windows Sever is fairly straightforward, being even simpler than Windows 10. Select `Custom Install` and select the only available partition as the install location, and away you go.

Once the OS has finished installing (this will take ~15 minutes of waiting), a prompt will appear to set a password to the Administrator account. Use the cif_admin password as described on the [[password management]] page.

Next, login using the Administrator account and set a static IP. Information can be found on the [[static IPs]] page.

## Adding Users

This is one place where Windows Server deviates significantly from Windows 10 and 11. 

TODO

## Enable Multiple RDP Connections

The chief reason for using Windows Server on this computer is that Windows 10 and 11 do not support having multiple concurrent RDP connections. What this practically means is that only one person may use the VM at a time. Given the goal of providing access to software to students, that limits the functionality significantly. While Windows Server can fulfill these needs, it does not do so out of the box.

TODO

## Installing and Licensing Software

TODO
