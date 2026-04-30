Lal is, well and truly, a special server in the hearts and minds of everyone.  It was previously [[gosha]], though before that time no one is truly sure as to its purpose in life.  It presently serves as the primary NFS server, hosting users' NFS home directories.  

It's set up in a quite weird way, so as to allow users to securely mount their directories if the host machine is kerberized, and placed on the 220 or 167 VLans.  There is technically an "open to the world" NFS share that University IT may complain about, but this computer is on the 220 VLAN, and, as such, is only accessible to the University Network.  Furthermore, this behavior is intended, and only houses a very few select files.  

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

MMmmmm NFS.  This server has bee somewhat of a problem child for us, both in terms of setup, and in terms of functionality.  If this has to be set up again, I would recommend removing the functionality of Kerberos encryption (krb5).  This will make your life much easier in the long run, and is something only a few servers still do on the 220 VLAN.  If you choose to do this, make sure to only let certain IP addresses have access to your shares (Namely [[Guinevere]], [[Korvax]], & [[jeorg]]), since these connections will be unencrypted.   


So, first things first, you need to install a couple of things with Apt.  
```sudo apt-get install nfs-kernel-server krb5-user libpam-krb5```

Next, you'll need to join Lal as a FreeIPA client, making sure a reverse DNS record exists.  

To configure the NFS server, copy the following information into the /etc/exports file: 
```
#Export for Roundtable (Without kerberos Authentication)
/mnt/nfs_share  ###.###.220.2(rw,sec=sys,async,root_squash,no_subtree_check)
/mnt/nfs_share  ###.###.220.3(rw,sec=sys,async,root_squash,no_subtree_check)
/mnt/nfs_share  ###.###.220.5(rw,sec=sys,async,root_squash,no_subtree_check)


#Export for Everything else (220 & 167) (With Kerberos Authentication)
/mnt/nfs_share  ###.###.220.0/24(rw,sec=krb5p,async,no_subtree_check,root_squash)
/mnt/nfs_share  ###.###.167.0/27(rw,sec=krb5p,async,no_subtree_check,root_squash)

#Test mount.  Publically accessible, has no other purpose beyond that.  
/mnt2   *(rw,async,no_subtree_check,root_squash)
```

Make sure that you have a Keytab for NFS on lal on [[Distress]].  Namely, under the services tab, add the following: 
```nfs/lal.cif.rochester.edu@CIF.ROCHESTER.EDU```.  This can be done via the command line as well, should you so choose.
On Distress:
```ipa service-add nfs/lal.cif.rochester.edu```

You will have to acquire a Keytab for the computer and service on [[Distress]] by way of the command line.  
On Distress:
```
sudo ipa-getkeytab -s distress.cif.rochester.edu \
  -p nfs/lal.cif.rochester.edu \
  -k krb5.keytab
```
Then, of course, copy that keytab file onto lal, and move it into the proper directory.  
On lal: 
```
scp $USER@lal.cif.rochester.edu:/home/%/krb5.keytab /home/$USER
sudo cp /home/$USER/krb5.keytab /etc/krb5.keytab
```

Now, of course, restart the nfs server
```
sudo systemctl enable --now nfs-server
```

Back on Distress, you'll have to modify some things to make freeipa-automount work, if we have any servers that so desire that behavior.  
Under Network Services -> Automount -> Default, you will have to add the following: <br>
To Auto.master: 
```
/home || auto.home --timeout=60 --ghost
```
To Auto.home: 
```
* || -fstype=nfs4,sec=krb5p,rw,soft,intr,x-systemd.automount lal.cif.rochester.edu:/mnt/nfs_share/&
```


And, you should be on your way!





