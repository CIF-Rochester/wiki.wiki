Lal is, well and truly, a special server in the hearts and minds of everyone.  It was previously [[gosha]], though before that time no one is truly sure as to its purpose in life.  It presently serves as the primary NFS server, hosting users' NFS home directories.  

It's set up in a quite weird way, so as to allow users to securely mount their directories if the host machine is kerberized, and placed on the 220 or 167 VLans.  

## Hardware
Component | Specs
--- | ---
System | PowerEdge R515
CPU | 2 x AMD Opteron(tm) 4228 HE @ 2.80 GHz
Cores/Threads | 2x (6/6), for a total of 12 threads.  
RAM | 64 GB DDR3
Storage | ```/``` 2x 250 GB Sata Hard Drive, RAID 1?  
Storage | ```/mnt/nfs_share``` 2.24 TB Raid 6 volume, comprised of 500 GB Sata Disks.  
Storage | ```Unallocated``` 4 TB RAID 1 volume, comprised of 2, 4 TB Sata Disks.  
IPs | ```###.###.220.32```
GPU | Matrox MGA G200eW
OS | Debian 13. 

## Setup.  

MMmmmm NFS.  There is a lot going on with this one.  I will add more in-depth things later on.  
  
The basic gist is this.  NFS is shockingly simple to set up on Debian by itself.  What makes things slightly more difficult is that we have separate requirements for security depending on the IP address (Which are controlled in /etc/exports.  

Some of these require authentication via Kerberos, which requires lal to be kerberized against [[distress]].  Additionally, NFS will need its own Keytab, located on the machine, for NFS specifically to authenticate with.  Any machine on one of the subnets does need this level of security, so as to ease much of the workload on lal (Since, lal itself is somewhat under powered).  

You will also need to edit the auto.home and auto.master files on distress, to allow for ipa-automount to function.  