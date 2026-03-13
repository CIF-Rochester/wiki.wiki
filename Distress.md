Distress is currently CIF's Primary IPA server.  It handles authentication (via LDAP and Kerberos) for pretty much everything, as well as serving as a portal to edit DNS records (And serve those DNS records to internal devices, as well as serving as a hidden master for [[abbott]] and [[costello]].  

Distress was previously CIF's Fallback IPA server (A fallback to [[citadel]], replacing [[crucible]] for this purpose.  This was short-lived, as [[citadel]] was decommissioned, and Distress promoted to being the primary IPA server, with [[malignity]] serving as its backup at present.  All of these actions were taken in Spring 2026



# Specifications
Component | Specs
--- | ---
System | HP Proliant ML110 Gen9
CPU | Intel Xeon E5-1620 V4 @ 3.8 GHz.  
Cores/Threads | 4/8
RAM | 1x8 GB DDR4
Storage | 160 GB
RAID | N/A
IPs | `***.***.220.29`
GPU | None
OS | Rocky Linux 10
PSU Count | 1

# Usage

When possible, make any changes to the IPA server on [[Citadel]] instead. Adding accounts and other actions can be flaky on Distress directly.

##Installation

Install Rocky Linux 10.  

Install FreeIPA and DNS
```
dnf install -y freeipa-server freeipa-server-dns
```

Run the following command, ensuring that it autodetects the primary IPA server.  
```
sudo ipa-replica-install --setup-ca --setup-dns --forwarder 1.1.1.1 --forwarder 1.0.0.1 --force-join --admin-password "<ADMIN_PASSWORD>" --ip-address=###.###.220.29
```

If that worked without issue, you're all set!  
If there were issues, you may have to mess around with the contents of the /etc/hosts file, or just in [[citadel]] in general.  
