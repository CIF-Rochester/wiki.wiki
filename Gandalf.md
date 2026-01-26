Gandalf is the computer that is connected to the swipe system for the lab.  It is connected to an Arduino, which reads data from a card swiper, and determines if a user can swipe in via LDAP with [[Citadel]].  Gandalf was installed in Fall 2025 after it's predecessor [[Hal]] started having issues, primarily relating to [[Hal]]'s being a Raspberry Pi.  

The hardware itself was previously used as [[Dantooine]].  

## Hardware
Component | Specs
--- | ---
System | OptiPlex 3010
CPU | Intel Pentium G2030 @ 3GHz
Cores/Threads | 1/2
RAM | 1x4GiB DDR3 (8 GB total)
Storage | 233gb HDD
IPs | ```###.###.220.134```
GPU | Integrated
OS | Ubuntu Server 24.04 LTS.  

Gandalf was set up according to the script laid out in https://github.com/CIF-Rochester/GateKeeper .  