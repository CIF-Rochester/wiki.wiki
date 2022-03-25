Desktop1 is a preliminary attempt at providing a suite of licensed or windows specific software to students on campus. It is a Windows Server 2022 computer configured to accept up to 10 concurrent remote connections.

# Hardware

Component | Specs
--- | ---
CPU | N/A
Cores/Threads | 4/8
RAM | 16 GB
Storage | 2x 500 GB HDD, 1x 120 GB SSD
RAID | Software RAID 1
IPs | `***.***.220.10`
GPU | Nvidia GIX 1060
OS | Windows Server 2022

# Setup

## Initial Install
 
The installation process for Windows Sever is fairly straightforward, being even simpler than Windows 10. Select `Custom Install` and select the only available partition as the install location, and away you go.

Once the OS has finished installing (this will take ~15 minutes of waiting), a prompt will appear to set a password to the Administrator account. Use the cif_admin password as described on the [[password management]] page.

Next, login using the Administrator account and set a static IP. Information can be found on the [[static IPs]] page.

Configure the non-boot drives (if present). Under Disk Management, select Action > create mirror. Select the two disks, and set the size to the maximum. Check `quick format` if you do not want this process to take forever.

Under Settings > Storage >  Change where new file are saved, set all of them to the bulk storage drives.

If a GPU is used, install the necessary drivers from Nvidia or AMD. For Nvidia Drivers, Select the Studio Drivers, and do not install GeForce Experience. 

## Adding Users

At this time, this VM is not configured to use the accounts on [[citadel]]. This is due to the use of Windows, but should be addressed when someone has time.

This is one place where Windows Server deviates significantly from Windows 10 and 11.

* Open `Computer Management`
* Go to System Tools >> Local Users and Groups >> Users
* Right click and select `New User`
* Set the username as netID, and fill in the full name.
* Set a temporary password
* Hit Ok
* If you intend to make the new account an Administrator, under groups, right click on that group and press `Add to Group`.
* Press Add, then type the username in the bottom box
* Hit Ok

All Administrators can access RDP by default, but normal users cannot. In order to fix that, repeat the steps for adding an administrator for the Remote Desktop Users Group.

## Configure RDP Connections

The chief reason for using Windows Server on this computer is that Windows 10 and 11 do not support having multiple concurrent RDP connections. What this practically means is that only one person may use the VM at a time. Given the goal of providing access to software to students, that limits the functionality significantly. While Windows Server can fulfill these needs, it does not do so out of the box.

* Open `Remote Desktop Setting`. This can be done with the search bar.
* check off `Enable Remote Desktop`
* under `Advanced`, disable Network Level Authentication. This will allow non-Windows computers to connect.
* Open `Edit Group Policy`. This can be done with the search bar.
* Navigate to Computer Configuration >> Administrative Templates >> Windows Components >> Remote Desktop Services >> Remote Desktop Session Host >> Connections
* Set `Limit Number of Connections` to enabled with value of 10.
* Enable automatic reconnection and single remote desktop per user to enabled

## Installing and Licensing Software

### ArcGIS Pro

ArcGIS Pro installation instructions and a download link can be found at [[https://tech.rochester.edu/software/arcgis/]].

Once downloaded, run the installer.

When ArcGIS is launched for the first time (on a user's account), it will ask for an account or for licensing credentials.

Select `Configure Licensing` at the bottom of the menu. The License type is `Concurrent Users`. 

Enter `ecm-lic-wp1.ur.rochester.edu` under License Manager and press OK. After a few minutes, it will finish.
