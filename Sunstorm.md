## Information
* Kerberized logins = Yes
* AFS client = Yes
* OS = Debian 7
* Model = Dell Poweredge 2900
* Architecture = x86-64
* Memory 8GB
* Processor = 2 Intel Xeon 1.6Ghz Quad Core
* Storage = 320GB HDD, 2 160GB SATA HDD with RAID setup)
* Redundant Power = Yes
* IP = static, `###.###.220.127`

Sunstorm is running Debian as a Dom0 for a Xen hypervisor.

## Background
Debian was chosen for Sunstorm as CIF's current favored choice in stable Linux operating systems for servers. Sunstorm and associated VMs may be used for any function to CIF's operations, including mission-critical services.

Xen was chosen as a hypervisor due to being an open source, well established Linux hypervisor. Xen is also well supported in Debian and has a history of being used by CIF for VM services.

## Setting up Sunstorm
A base minimalistic install of Debian 7.0 was performed, however, as the PowerEdge's networking card requires non-free drivers it had to be loaded on after install from a flash drive.

Xen was then installed following the instructions in wiki.debian.org/Xen and was configured to have a static memory amount of 512MB.

This was achieved by editing /etc/default/grub setting <code>GRUB_CMDLINE_XEN="dom0_mem=512M"</code> and setting <code>(dom0-min-mem 512)</code> and <code>(enable-dom0-ballooning no)</code> in xend-config.sxp
Additionally acpid should be disabled to prevent the system from going to sleep. This can be done by running <code>service acpid stop</code> and made permanent with <code>insserv -r acpid</code>

## Setting up Xen VM's

Debian guests were then configured according to http://wiki.xen.org/wiki/Debian_Guest_Installation_Using_Debian_Installer and a base config was created in <code>/root/XenVMs/skeleton.cfg</code>.

New VM's can be created by copying the skeleton file and making the changes indicated in it, then creating the LVM partition for the VM
with the command <code>lvcreate -L<size in MB i.e. 15360> -n<name> Primary</code>. Once the config file has been edited the VM can be launched with <code>xm create <path to file></code> and can then be connected to with <code>xm console <VMname></code> and the Debian install process should start. Once the install process has completed make the changes indicated in the config file and relaunch the VM with
the same command.

## VMs
The following VM's are running on Sunstorm:
* [[Wintermute]]
* [[Magi]]