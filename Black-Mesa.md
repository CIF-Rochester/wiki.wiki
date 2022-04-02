Black Mesa is our backup and file server. It runs TrueNAS for its OS.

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

TrueNAS does not use the same configuration as in [[Setting up an IPA Client]]. IPA is currently not set up, so use the CIF Admin account under root for logging into the web portal (http://blackmesa.cif.rochester.edu) and adjusting settings.

## Backups

To start doing backups for a new server called `<servername>`, follow these steps:

1. In Black Mesa's panel, go to `Services > Rsync > Rsync Modules` and click the `Add` button. Use the following image as a reference for how to configure the module. Note that the fields shown in the red boxes should have `hal` replaced with `<servername>` or use the IP for the server.

[[images/black_mesa_rsync_settings.png|No alt text]]

2.