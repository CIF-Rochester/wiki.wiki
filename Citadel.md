Citadel is CIF's main IPA server. It handles account authentication and coordinates DNS records for servers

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