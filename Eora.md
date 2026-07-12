Eora was originally a lab machine.  However it had been reassigned to be CIF's main DNS server.  It is presently a lab computer once more.  

Eora was CIF's Primary Public DNS server. It was a very short lived, and was only on for about 2-3 months between the end of 2025 and 2026.  It was fully taken offline on January 25nd, 2026, and replaced by [abbott](https://github.com/CIF-Rochester/wiki/wiki/costello)

~~After it's duty as a DNS server had been finished, it had been returned to it's rightful place as a lab computer, serving as the computer connected to the main projector in the lab.~~

As is tradition for Eora (or so it seems at this point), it was taken out of retirement (again), to serve as a standby server on the 167 VLan during summer of 2026.  This is planned to be temporary, and should be transitioned out of this role come fall of 2026.  

## Hardware
Component | Specs
--- | ---
System | OptiPlex 9020 00
CPU | Intel i5-4590
Cores/Threads | 4/8
RAM | 2x4GiB DDR3
Storage | 500gb HDD
IPs | ```###.###.220.???```
GPU | Integrated
OS | Debian 13 

## Installation for Standby server.  

Install Debian.  Create cifadmin user.  That is all.  Literally nothing was done here except install Debian.  If anything else is needed during the summer, it can be installed as need be.  

## Installation For Lab Stuff

See [[Setting up a new Lab Computer]]

## Old
### Installation for DNS stuff

Eora was weird, and did all of the pulling of it's DNS records through dyndb-ldap. This is not a very supported method, at least in Debain, so [abbott](https://github.com/CIF-Rochester/wiki/wiki/abbott) and [costello](https://github.com/CIF-Rochester/wiki/wiki/costello) do it in an entirely different way. The exact documentation for how [eora](https://github.com/CIF-Rochester/wiki/wiki/Eora) and [talos](https://github.com/CIF-Rochester/wiki/wiki/talos) were set up has since been lost to time (The page didn't save) : ( For a modern guide on how to set up a DNS server, see [Setting Up a DNS Secondary (Slave)](https://github.com/CIF-Rochester/wiki/wiki/Setting-Up-a-DNS-Secondary-%28Slave%29)

###Issues for DNS stuff

One ongoing issue is IT's systems still refer to Eora as [Neuromancer](https://github.com/CIF-Rochester/wiki/wiki/Neuromancer). As far as we can tell, this is an issue on their end. The implications of this is that occasionally IT will ask about [Neuromancer](https://github.com/CIF-Rochester/wiki/wiki/Neuromancer), and they mean Eora.