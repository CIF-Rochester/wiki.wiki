[[Milk vm]] was a VM, running on [[Hosnian]].  It was decommissioned shortly after it was discovered that MIF's website (And the server itself) had gotten hacked, in part due to an insecure password, and in part due to a vulnerability in PHP.  


## Hardware
Component | Specs
--- | ---
System | KVM/QEMU Standard PC.  
CPU | Intel(R) Core(R) i7-6700 @ 4 GHz
Cores/Threads | (2/2)
RAM | 4 GB DDR5
Storage | 40GB virtual disk.  
IP | br0: $$$.$$$.254.100
OS | Debian 13

## Installation.  

Honestly, it's pretty easy to migrate VMs between machines like what was done here.  (This was done by design).  Basically, it's just a matter of copying over the qcow2 file and configuring proxmox on [[Hosnian]] to act like it did on [[leslie]].  You'll have to change IP addresses, but that's pretty much it.  

Considering that this is the only VM to which was run this was at the time in which [[Hosnian]] was set up for its present purpose, you should never have to deal with this again.  

Note that you will have to set up a virtualhost on [[eta-vm]] to proxy over to the IP address that [[milk vm]] is on!  

## The decommissioning.  

This VM was taken out back, shot, taken all the way to mount doom, then thrown into the fires there.  Which is, to say, the VM is no more.  [[Milk2]] got a similar treatment, though somewhat less ceremoniously. Although it was theoretically possible to salvage the VM, it was not worth the hassle (It was easier and safer for me to remake the MIF website that figure out everything that was broken into and fix the wordpress database...).  

To the best of our knowledge, [[milk2]] was actually hacked a few times, once due to the PHP vulnerability of 2026 (CVE-2026-109618 and CVE-2026-109619), and once due to an insecure password.  This was resolved with the creation of [[milk3 vm]].  Various steps were taken to make sure this would not occur in the future, which we believe to be sufficient.  

Notably, it is behind a secondary firewall, in a DMZ inside of a DMZ, passwords have gotten much stronger, and the machine is auto-updating.  Quite nifty, if I do say so myself.   