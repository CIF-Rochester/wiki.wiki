Normandy is presently a secondary game server, hosting a number of Minecraft servers, and taking workload off of [[Hosnian]].  It is set up fairly standard, considering its purpose.  

Normandy was previously our main VM server. It hosted our website, one of our DNS and IPA servers, game servers, and any other services we wishe to run in a VM. It was decommissioned for this purpose fully on January 28th, 2026.  CIF, as of this time, no longer operates any VMs.  The VMs that were running on Normandy were migrated to other places.  Namely [[Immora]] & [[Fire]] to [[Malignity]], [[Crucible]] to [[Distress]], [[Talos]] to [[Costello]], and [[Dos5]] to a home yet to be determined.  During the time it was running VMs, it was running CentOS 8, which was EOLd quickly after it was installed, causing many issues in 2025 and 2026.    
It was donated to CIF by IT in 2019.

## Hardware
Component | Specs
--- | ---
CPU | x2 Intel E5-2687W
Cores/Threads | 16/32
RAM | 8x16GB DDR3 ECC
Storage | 1x160GB HDD, 3x500GB HDD
RAID | The 3 500GB hard drives are RAID 0'd together.  
IPs | eno1: `***.***.220.24`
GPU | NVIDIA Quadro 2000
OS | Debian 13
PSU Count | x1

#New Stuff
## Pufferpanel Setup, etc.  
Setting up a second computer as a node is fairly easy in Pufferpanel!  There are some things you should do first, though.  
Namely, you should set up a partition table and format the 1.5TB RAID 0 Mega drive (Or whatever you are using at the time).  My preferred way of doing this is with `# cfdisk /dev/sdX` and '# mkfs.ext4 /dev/sdX1'.  Presently, it is set up to have only one partition.  

Next, use `# blkid` to get the UUID of the drive you just made.  It should list it out.  
you are going to want to automount the drive on boot to the directory in which pufferpanel places its servers, which is ` /var/lib/pufferpanel/servers`.  

This should look something like the following: 
```
UUID=########-####-####-####-############       /var/lib/pufferpanel/servers    ext4    defaults        0 2
```

Raid 0 increases performance a lot for read/write heave applications, which running a Minecraft server is.  I will warn caution concerning the risks of Raid 0.  Namely, the fact that there is absolutely no redundancy, so if a drive fails, all data is lost.  You should be doing this anyways, but make sure the files are backed up frequently!

# Old Stuff.  
## Managing VMs
Our VMs run using QEMU and are managed using Virtual Machine Manager. There are two primary ways to access virt-manager.

### Method 1 (Prefered, Linux only) - X Forwarding

X Forwarding is a method of displaying a GUI on the client side of an SSH connection. Unfortunately, it is best used on Linux, but feel free to try on other OSs, but it will take some client side configuration.

* SSH into Normandy with a `-Y` flag after the IP/device name
* Example: `ssh user@normandy.domain -Y`
* call `sudo virt-manager`
* wait a few seconds, and Virt-Manager will open on your computer

If there is an error to the tune of `X11 connection rejected because of wrong authentication`,
run this command `export XAUTHORITY=$HOME/.Xauthority`.
### Method 2 - RDP

The second, and more universal method is to use RDP to access Normandy as a remote desktop. Using RDP can be found [here](rdp).

## Creating new VMs

Open Virtual Machine Manager. Press the button to create a new virtual machine.

1. Choose `Local Install Media` and press `Forward`
2. Choose an OS from the dropdown (if available) or click `Browse` and go to the `opt` directory to find OS images.
  - If the OS desired is not present, add the `.iso` file that you would like to install to `/opt`, then refresh the installer page.
3. If no OS is detected, uncheck "Automatically detect..." and type in an operating system in the search bar
4. Select Memory and CPUs. It's recommended to have Memory = 2048 * CPU, e.g. 4096 MiB Memory and 2 CPUs is good for many situations
5. Make sure to enable storage. 20 GiB is usually used for VMs that don't have any special storage requirements
6. Give the VM a name
7. For network, choose:
  - `eno1` in Bridge mode to make the server accessible across UR Connected networks
  - `enp7s0` in Bridge mode for DMZ access
8. Click `Finish` and go into the VM to follow the [[OS installation]] process