Black Mesa was formerly our backup and file server. It ran TrueNAS for its OS.  The hardware is now used as CIF's Debian Mirror, located at http://debian.cif.rochester.edu.  See [[debian]] for this hardware, in its present iteration, for its present purpose.  Much of the information on this page is irrelevant, and incomplete.  

If you intend to make a backup server (which you should), please do not use TrueNAS.  There exists valid backup solutions on Debian that are simpler to use, and simpler to maintain, which would preferable for obvious reasons. 

## Hardware
Component | Specs
--- | ---
CPU | Intel(R) Xeon(R) CPU E5-2430L v2 @ 2.40GHz
Cores/Threads | 6/12
RAM | 32 GiB
Storage | 8x1TB HDD
RAID | It's complicated
IPs | eno1: `***.***.220.11`
GPU | None
OS | TrueNAS 12.0
PSU Count | x2

## RAID Configuration

Black Mesa contains a H710 hardware RAID controller, which requires each physical disk to be in a virtual RAID disk to be visible to the operating system. Hardware RAID settings are managed in the BIOS > Device Details > RAID Configuration. Since TrueNAS wants access to each physical disk, the following configuration was created:

Virtual Disk | RAID Config | Physical Drives
--- | --- | ---
vd01 | RAID 1 | 0, 1
vd2 | RAID 0 | 2
vd3 | RAID 0 | 3
vd4 | RAID 0 | 4
vd5 | RAID 0 | 5
vd6 | RAID 0 | 6
vd7 | RAID 0 | 7

TrueNAS is installed onto `vd01` (`da0`, in the OS). The other drives are all added to the storage pool in the TrueNAS configuration (`da1` - `da6`).

## Authentication

TrueNAS does not use the same configuration as in [[Setting up an IPA Client]]. IPA is currently not set up, so use the CIF Admin account under root for logging into the web portal (http://blackmesa.cif.rochester.edu) and adjusting settings.  Ensure the username is root not cifadmin.

## Backups

To start doing backups for a new server called `<servername>`, follow these steps:

1. Create a new dataset for the server backups: Go to `Storage > Pools`, click the three dots next to the `backups` dataset and select `Add Dataset`. Name the dataset `<servername>` and leave all the other settings.

2. In Black Mesa's panel, go to `Services > Rsync > Rsync Modules` and click the `Add` button. Use the following image as a reference for how to configure the module. Note that the fields shown in the red boxes should have `hal` replaced with `<servername>` or use the IP for the server.

[[images/black_mesa_rsync_settings.png|No alt text]]

3. Add the following to the crontab file (using `crontab -e` as root) on the server to back up. If more folders specific to the server need to be backed up, add them after `/opt` in the command.

```crontab
0 3 * * 5 rsync -av / rsync://blackmesa.cif.rochester.edu/backup_<servername>
```

### Backup Snapshots

Black Mesa has a periodic snapshot task for the `backups` dataset, which will create a snapshot for each backup dataset inside of it.

Following the configuration from the previous section, each server will rsync its files every Friday at 4 a.m., then TrueNAS will take a snapshot of each server's backup between 2-5 a.m. each Saturday. Snapshots are held for 15 weeks.

### Restoring Backups

TODO