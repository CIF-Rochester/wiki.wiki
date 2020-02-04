## Information
* IP = `192.168.1.8` and `###.###.220.18`
* Purpose = Backup Server
* Kerberized logins = No
* AFS client = No
* OS = Debian 8.7.1
* Model = Dell PowerEdge 2850
* Architecture = x86-64
* Processor = 2x 3.6GHz Intel Xeon
* Memory = ???
* Storage = 2x 36.4GB Ultra160 SCSI HDDs in RAID 1, 4x 73GB Ultra320 SCSI HDDs in RAID 5
* Redundant Power = Yes

Plunger is the thing that gets you out of sticky situations. It's the server that manages the process of backing up the rest of CIF's servers (well, many of them at least). It has approximately 220GB worth of space to store backups, and is also connected to an LTO-2 tape drive for copying those backups to be taken offsite (i.e. up to floor, out of the [[Lab]]). Plunger was taken off-line in Fall 2019.

## Setup
### Tape Drive
One of Plunger's capabilities is to be able to copy backups onto tape for storage offsite. This is accomplished using a Quantum CL1002 LTO-2 tape drive connected to an external SCSI port on the server.

If the server you're using doesn't have an external SCSI port on it, you'll need to install an additional SCSI controller card that has
one. We used an old PCI-X SCSI RAID controller for this, but simpler controllers should work too (as long as they have the right type of external SCSI connector available).

Install the necessary card in the server, then connect the tape drive to an open SCSI channel with the appropriate cable. On the back of the drive, select an appropriate SCSI ID (if it's the only device on the channel, 0 should work). You may also need to connect a SCSI terminator to the spare SCSI jack on the tape drive.

If you're reusing a RAID card from another server (like we did), you will probably need to clear out its previous configuration. When you're configuring RAID (below), go into the setup utility for the controller with the tape drive on it and delete any configured arrays (or use the "Clear Configuration" option, if there is one). NOTE: If both the internal and add-in RAID controllers are Dell PERC series adapters, the 2 setup utilities may be combined into one. In that case, be sure to use the "Select Adapter" option to choose the right controller!

### RAID Setup
Plunger is currently configured with 2 separate RAID arrays: one RAID 1 with 2 36.4GB drives, and one RAID 5 with 4 73GB drives. The first array houses the OS, software, etc., while the second one is entirely devoted to storing the backups.

Install the drives in their appropriate slots. We put the 2 drives of the first array in slots 0 and 1, and the remaining drives in slots 2 through 5. Then, boot the server into RAID setup (hit Ctrl+M at the prompt). Clear the current configuration, then proceed to create a new configuration. Select the first two drives, and configure them as a RAID 1 array. Then, go back and select the remaining drives,
and configure those as a RAID 5 array. Once all that is complete, go ahead and exit. It will prompt you to reboot the server; hit Ctrl+Alt+Del.

### OS Setup
Now, boot the Debian install disc. Start out going through the usual setup steps, until you get to the partitioning screen.

When you get to partitioning the drives, select "Manual". On the next screen, select the first drive (the RAID 1 array). When asked if you want to create a new partition table, select Yes. Now, select the newly-appeared free space under that first drive. Choose the option to automatically create partitions in the free space (should be the second option), then choose "All files in one partition". You should now have two partitions (/ and swap) set to be created on the first array.

Now, for the second array, start out doing the same thing (new partition table, select free space). This time, however, you need to select the first option ("Create a partition"). It will give you a series of options to configure. Create an ext4 file system, and have it mount at /backups. Once you've got that, hit Finish.

Once all that is set, hit "Finish partitioning and write changes to disks" (and hit Yes).

The rest of the OS installation is pretty straightforward. No package usage survey, select RIT mirror, etc. When asked what software you want, select only the SSH server and standard system utilities. When prompted to install GRUB to the MBR, install it on /dev/sda (the first array).

### Software Installation
You will need to install the following packages:
* mt-st: provides a version of the mt command that works with our tape drive
* rsync: used for copying files into our backups
* cifs-utils: used for mounting Windows shares (for backing up Windows servers)

Install these packages with:
<pre>sudo apt-get install mt-st rsync cifs-utils</pre>
### Setting Up Samba

With Windows being what it is, getting this whole thing set up to be able to copy from Windows shares is something of a mild pain. Start by editing <tt>/etc/samba/smb.conf</tt> and setting the <tt>workgroup</tt> option at the top to <tt>cif.rochester.edu</tt>. Save that,
then restart nmbd, smbd, and winbind.

Now, because apparently either Windows or Samba doesn't know what "Everyone" means, jump onto [[Labmistress]] and create a user (in the
Special Users OU) for this server (if that hasn't already been done). You don't need to add it to any groups. Keep track of the username and password you decide on; you'll need them later.

### Installing the CIF Backup Scripts
Grab a copy of the CIF-Backup suite of scripts from GitHub (or wherever it may be). Create the directory <tt>/opt/cif-backup</tt> on Plunger and place the files there. Make them executable as needed. Then, follow the included instructions (TO BE WRITTEN) to build your backup configuration files (or copy a previous set from an old installation).

Now, we need to set this up to run automatically via cron. Write this next.