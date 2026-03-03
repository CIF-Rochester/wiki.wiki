Citadel was CIF's main IPA server.  [[distress]], previously a replica of Citadel, replaced Citadel as the primary in February of 2026. [[floppy]] became the new secondary, replicating [[distress]].  It handled account authentication and coordinated DNS records for servers. 

A brief attempt was made to change the purpose of Citadel's hardware (namely as a router for the lab machines), though this was extremely short-lived, due to some inherent hardware compatibility issues with modern versions of Linux.  Debian 13 will not install on the machine, due to the way its raid card works. IF you upgrade from Debian 7 to Debian 13, Debian will start, than immediately kernel panic.  Though this is likely fixable, due to its age and the number of problems it has given us, it was decommissioned in February 2026.  

# Hardware
Component | Specs
--- | ---
CPU | x1 Intel X5570
Cores/Threads | 4/8
RAM | 4 GB DDR3 ECC
Storage | 2x144GB HDD
RAID | RAID 1
IPs | `***.***.220.31`
GPU | None
OS | Rocky Linux 9

# Usage

## Accounts
Managing accounts for the IPA server can be found in the [[Lab Accounts|Lab-Accounts]] page.

## DNS Records

See [[DNS Management]].

## Configuring new computers

See [[Setting up an IPA Client]] for instructions on how to configure a computer with IPA.

## SSL Certification Errors

In 2023, the SSL certificates expired despite the fact they should be auto-renewed. This resulted in the IPA server being inaccessible. To fix this, SSH into Citadel and run the command, `ipa-cert-fix`. If that doesn't work, try updating dnf and restarting the system. 

If that still doesn't work, then you've wandered into unexplored territory. Good luck.

## Host Based Access Control (HBAC)

These settings (found in the `Policy` tab) allow choosing which user groups can access which hosts. Currently, two important rules exist:

- `allow_all`: For giving SSH access to full members and associate members to "public" hosts. To edit which hosts are public, add/remove hosts to the `public` host group.
- `allow_privileged`: Allows admins and trusted users SSH access to all servers.

## Restoring To Backup
In October of 2025, due to a server SSH mixup, Citadel's IPA software was unintentionally uninstalled.  The resulting mess took over a week to resolve and took down a number of key lab systems including swipe access, computer lab accounts, and Anderson 3 ethernet.  The issue also brought to CIF's attention a number of key failures and short comings regarding how server backups are handles.  To prevent another issue, this section attempts to outline how to restore ipa accounts should Citadel face another outage.

 - Every week, an automate Python scripts SSHs into most CIF servers to perform routine library updates and notify board of any possible distro upgrades.  This script has also been configured to run 'sudo ipa-backup' on Citadel which creates a FreeIPA backup at '/var/lib/ipa/backup'.  If for whatever reason, these backups are not available on Citadel, the files are also backed up onto [[Black Mesa]].  To restore to a previous backup, run 'sudo ipa-restore'.  It is important to note such backups are device specific.  Backups from Crucible cannot be restored to Citadel nor can previous backups be restored should Citadel require a fresh OS install.
 - It is also (in theory) possible to restore Citadel from a replica, although this is untested by CIF.  FreeIPA includes a 'ipa-replica-install' command, designed to easily to recreate replicas of existing master IPA servers.  In theory, one could fresh install Citadel's IPA using 'ipa-replica-install'.  This would create an IPA replica of whatever master IPA server was replicated which could then be promoted to master.  I would like emphasize that none of this has been tested.
 - Should all else fail, run 'kinit admin' and 'ipa user-find --all --sizelimit=0' in Crucible to print out all user information.  This information can either be added manually to a fresh IPA install or added via the python_freeipa library using an automated script.  This is how data was restored in October 2025.  The unfortunate downside is that there is no easy to restore passwords, meaning all user passwords must be reset.