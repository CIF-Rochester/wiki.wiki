This page is dedicated to setting up a new server.  If you wish to set up a lab computer, see [[Setting up a new Lab Computer]].  As with the "Setting up a new Lab Computer" page, these instructions serve as a general checklist when setting up a new server.  For more details, see each process' individual page.

# Installation
Install your operating system of choice.  At the time of writing (December 2025), the majority of CIF's servers are Debian based with a select few running RHEL.  In either case, ensure that the server is set with a static IP, DNS servers, gateway, etc.  Such information should be as follows:

Item | 220 vLAN | 167 vLAN
--- | --- | ---
IPs | see [[Network Map]] | see [[Network Map]]
Gateway | `***.***.220.250` | `***.***.167.65`
DNS / Name Servers | `***.***.167.66`,`***.***.167.67`, `1.1.1.1`, `1.0.0.1` | `***.***.167.66`,`***.***.167.67`, `1.1.1.1`, `1.0.0.1`
Subnet Prefix Length | 24 | 27

As per convention, servers should have an IP between ***.***.220.1 and ***.220.39.  The number of servers on the 167 VLAN should be kept to a minimum.  Unless it is a DNS server, Web server, or has a VM performing that task, it should be on the 220 subnet.  If said server is in fact a DNS server, its IP must be ***.***.167.66 or ***.***.167.67

# IPA (if applicable)
If the server requires IPA client, the installation is identical to that of a lab computer.
```
sudo apt install freeipa-client
sudo ipa-client-install --mkhomedir
```

If the server also requires automount, NFS automount can be set up with ```sudo ipa-client-automount``` and editing ```/etc/nsswitch.conf``` to include ```automount:  files sss```
# Agents
A server may have up to two different agents: one for IT and security vulnerability management, and one for CIF's one server monitoring system.
## Spscanner
IT's agent works by adding a new user named "spscanner," giving it a specific SSH key, providing IT a backdoor into CIF servers.  This should be done for all servers.