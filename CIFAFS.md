CIFAFS was a Dell Poweredge 1400.  It has 2 Pentium IIIs, each running at 1 GHz, whilst also having 2 GB of RAM.  Certainly a High End Server for 2000!  It uses SCSI drives as its main storage method, though you could *technically* put an IDE drive in it (Though this would mean you couldn't use the CD drive (Due to some weird master/slave schenaniganry).  CIFAFS was thrown out in F 2022, then picked up by me, independent of CIF.  It was returned to CIF in S 2026.  

Additionally, it appears that CIFAFS also refers to another, newer Dell Poweredge computer, the exact details of which are unknown.  Pretty funny, eh?  (Don't do this..)

# Overview
CIFAFS (also known as blackhole) is our AFS server. It resides at `###.###.220.11`.

The AFS adminsistrator is afsadmin/admin@CIF.ROCHESTER.EDU

It supports [[Kerberized logins|Kerberizing-Linux]].

# Setup
This is mostly derived from [here](http://techpubs.spinlocksolutions.com/dklar/afs.html).

## Disk Partitioning
The root partition should be about 10GB, and another partition should be created with as much space as possible to use as a vice partition for AFS data.

## Kerberos
Kerberos is required for OpenAFS, so get started by installing and configuring it.

<pre>apt-get install heimdal-clients
</pre>
However current versions of OpenAFS use old crypt (DES) so support must be enable in <tt>/etc/krb5.conf</tt> add the folowing line to the <tt>libdefaults</tt> section.

<pre>allow_weak_crypto = true
</pre>
There may be a way around this. If there is it should be done as this is a bad thing.

## OpenAFS
### Pre-install
First make sure that you will be provided all the configuration options you need during install.

<pre>sudo dpkg-reconfigure debconf
</pre>
Setting interface to Dialog and priority to low.
### Kernel Module
Then install the OpenAFS kernel module.

<pre>sudo apt-get install build-essential dkms linux-headers-`uname -r`
sudoapt-getinstallopenafs-modules-dkms
</pre>
### Client
Then install the client (it will be needed later to configure the server)

<pre>sudo apt-get install openafs-{client,krb5}
</pre>
and provide the following configuration settings.

<pre>AFS cell this workstation belongs to: cif.rochester.edu

SizeofAFScacheinkB?4000000

RunOpenafsclientnowandatboot?No

LookupAFScellsinDNS?Yes

EncryptauthenticatedtrafficwithAFSfileserver?No

Dynamicallygeneratethecontentsof/afs?Yes

Usefakestattoavoidhangswhenlisting/afs?Yes
</pre>
#### Client Cache
Create a cache for the client in a disk image rather than on it's own partition:

<pre>cd /var/cache
ddif=/dev/zeroof=openafs.imgbs=10Mcount=430#(~4.3GBpartition)
mkfs.ext4-Fopenafs.img
sh-c"echo'/var/cache/openafs.img/var/cache/openafsext4defaults,loop02'>>/etc/fstab"
tune2fs-c0-i0-m0openafs.img
</pre>
Mount the image <tt>mount /var/cache/openafs</tt> and verify that it works.

### AFS Server
Install the OpenAFS server:

<pre>apt-get install openafs-{fileserver,dbserver}
</pre>
Setting the cell to <tt>cif.rochester.edu</tt>
#### Configuration
##### <tt>/etc/hosts</tt>
Comment out references to the server in <tt>/etc/hosts</tt> except for the localhost line.
##### Keytab
Create an <tt>afs</tt> user on [[labmistress]] or [[labmaster]] if one does not already exist.
On the same machine run the following commands (as an administrator):

<pre>setspn -A afs/cif.rochester.edu afs
ktpass-princafs/cif.rochester.edu@CIF.ROCHESTER.EDU-mapuserafs@CIF.ROCHESTER.EDU-mapOpadd-outC:\Users\<username>\Desktop\afs.keytab+rndPass-cryptoDES-CBC-CRC+DesOnly-ptypeKRB5_NT_PRINCIPAL
</pre>
Copy the keytab over to the machine you're installing on and run:

<pre>asetkey add <kvno> afs.keytab afs/cif.rochester.edu
</pre>

Where <tt><kvno></tt> is the key version number of the keytab.

##### Vice Partitions
AFS uses "vice partitions" to store its data.
Create an ext4 file system on the partition you made to use for afs data:

<pre>mkfs.ext4 /dev/<path to block device>
</pre>
If this fails, try running the following before following this section and then reboot:

<pre>dmsetup ls
dmsetupremove<nameofAFSdataLVM>
mdadm--stop/dev/md<#ofraidforAFSdata>
</pre>
and ensure that it will be mounted on boot:

<pre>sh -c "echo '/dev/<path to block device> /vicepa ext4 defaults 0 2' >> /etc/fstab"
mkdir-p/vicepa
mount/vicepa
</pre>
##### Server
To verify that afs knows about the key run:

<pre>sudo bos listkeys blackhole -localauth
</pre>
If your key is there and your vice partition is mounted run

<pre>afs-newcell
</pre>
If that succeeds then get Kerberos and AFS credentials as the administrative user you specified:

<pre>kinit <username>
aklog
</pre>
and then run:

<pre>afs-rootvol
</pre>
If everything works your AFS server should be functional.

Then renable the client to launch at boot by setting <tt>AFS_CLIENT</tt> to true in <tt>/etc/openafs/afs.conf.client</tt>.

At this point it should be possible to disable weak crypto.

### Post Install
Reconfigure debconf to make future package installations less tedious. Set the interface to Dialog and priority to high.
<pre>sudo dpkg-reconfigure debconf
</pre>