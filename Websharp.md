Unfortunately, sometime during April 2026, after Websharp has been replaced, it was discovered that its Integrated Network Card had died.  Though we have some replacements for it, not much effort has been put into bringing it to a fully functional state, as, though it is a cool piece of hardware, it is a bit antiquated.  One day it will get fixed though!  : )

~~Websharp is presently our primary DHCP server for the lab.~~  It is an Apple Xserve G5 from 2005, and replaced [[Ben]] for this purpose in late 2025 after a series of cascading failures identified some... unique quirks about the CIF network.  

Directly, Websharp is a combination of components from [[Web1]] and [[Webplusplus]] (Two servers were generated from this, Websharp and Web1/Webplusplus (which doesn't directly have a name)).  Some describe this as an "Unholy Union", but (don't) listen to them.  It's wonderful : )

# Hardware
Component | Specs
--- | ---
CPU | x2 POWER G5s, 2.0GHz // PPC970FX
Architecture | ppc64
Cores/Threads | 2/2
RAM | 2 GB DDR ECC
Storage | 1x250GB HDD
IPs | ###.###.220.5
GPU | ATI Radeon 7200
OS | ArchPOWER!

# Setting up ArchPOWER

If you've gotten to this point, god help you.  I hope you've installed Arch before.  If not, you're in for a real treat!  
These are some great resources, should you so desire to look at them

Arch Install Guide: https://wiki.archlinux.org/title/Installation_guide#

ArchPower NewWorld PowerMac Install notes: https://github.com/kth5/archpower/wiki/Installation-%7C--NewWorld-PowerMac-with-Grub

## General Installation

So, first things first, acquire an ISO of ArchPOWER from https://archlinuxpower.org/iso/archpower-current-powerpc64.iso
Once that's downloaded, burn it onto a CD.  A CD-RW is fine for this, if you have one floating around.  
Load the CD into the XServe by way of the disc slot on the front.  This must be done while the device is on, since it is a slot-loading disc drive.  
The device will boot to CD if there is no bootable OS on its hard drive.  If you need to boot into ArchPOWER while there is a bootable OS on it's hard drive, hold the alt/option key on a MAC keyboard while it boots, and you should see a menu to select which device to boot from.  
Once ArchPOWER boots, you'll need to start partitioning your drive! 

For the sake of ease, I am going to presume that the drive that is in the computer is connected to /dev/sda

run the following command to start formatting the disc drive.  As a warning, this will modify the partition table, so be warned that any data on this drive will no longer be obtainable!  
<pre> mac-fdisk /dev/sda
</pre> 
you'll be greeted with a prompt that says "Command (? for help):" 
<pre> i
</pre>    
if it says "map already exists, do you want to reinit?" 
<pre> y
</pre> 
view the partition map
<pre> p
</pre> 
Create a the Bootstrap Partition
<pre> C
 64
 32M
 bootstrap
 Apple_Bootstrap
</pre> 
Create the Swap Partition
<pre> C
 Whatever it says the base of "Extra" is. 
 16G
 Swap
 APPLE_UNIX_SVR2
</pre> 
Ensure that our new partition are in our partition map
<pre> p
</pre> 
If everything is all good, write it out
<pre> w
 y
</pre> 
Now, we need to format our partitions
<pre> mkfs.ext4 /dev/sda4
 mkswap /dev/sda3
 hformat /dev/sda2
</pre> 
we're going to want to mount some of these right now
<pre> mount /dev/sda4 /mnt
 swapon /dev/sda3
</pre> 
And now, we install Arch itself and a couple base packages
<pre> pacstrap /mnt base linux-ppc64 linux-firmware hfsutils grub nano dhcpcd
</pre> 
After that, we need to mount our bootstrap partition and set up grub on it. 
<pre> mkdir /mnt/boot/grub
 mount /dev/sda2 /mnt/boot/grub
 genfstab -U /mnt > /mnt/etc/fstab
 arch-chroot /mnt
 grub-mkconfig -o /boot/grub/grub.cfg
 grub-install
</pre> 
And now, we need to install and set up everything on the arch side, while we're chrooted into it

Setup time zones and clocks
<pre> ln -sf /usr/share/zoneinfo/US/Eastern /etc/localtime
 hwclock --systohc
</pre> 
Set up our localization by commenting out "en_us.UTF-8"
<pre> nano /etc/locale.gen
</pre> 
generate our locales
<pre> locale-gen
</pre> 
configure a hostname by typing the hostname here: 
<pre> nano /etc/hostname
</pre> 
generate a new initramfs
<pre> mkinitcpio -P
</pre> 
set the root password
<pre> passwd
</pre> 
    
enable the dhcp system on the computer so you have internet on boot
<pre> systemctl enable dhcpcd.service
</pre> 
    
You may want to set up a local account in addition to root, and configure it to be a sudo user
<pre> pacman -S sudo
 useradd -m user_name
 usermod -a -G wheel user_name
 passwd user_name
</pre> 
To enable sudo for the new user, you will want to modify the /etc/sudoers file and uncomment the line that specifies "Uncomment to allow members of group wheel to execute any command".
<pre> nano /etc/sudoers
</pre> 
now, before you restart the machine, you are going to need to "bless" the install, so the XServe boots into it without issue. 
<pre> umount /dev/sda2
 hmount /dev/sda2
 hattrib -t tbxi :grub
 hattrib -b :
 humount
</pre> 
    
Now, restart, and you should be in ArchPOWER!  A modern version of linux, on a PowerPC!

## Configuring it as a DHCP server!

TODO : )
Really though, it's pretty bog standard for dhcpd, 
I'll update it as soon as I get down to the lab to look at the config file.  -JG