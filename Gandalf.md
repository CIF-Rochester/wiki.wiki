Gandalf is the computer that is connected to the swipe system for the lab.  It is connected to an Arduino, which reads data from a card swiper, and determines if a user can swipe in via LDAP with [[Distress]].  Gandalf was installed in Fall 2025 after it's predecessor [[Hal]] started having issues, primarily relating to [[Hal]]'s being a Raspberry Pi.  

In Spring, 2026, Gandalf took on the job of [[Trantor]], in addition to being the swipe access computer.  It was determined that one Dell Optiplex was more than sufficient for the two tasks, though during this migration Gandalf was transitioned from Ubuntu Server 24.04 LTS to Debian 13.  

The hardware itself was previously used as [[Dantooine]].  

## Hardware
Component | Specs
--- | ---
System | OptiPlex 3010
CPU | Intel Pentium G2030 @ 3GHz
Cores/Threads | 1/2
RAM | 2x2GiB DDR3 (4 GB total)
Storage | 160gb HDD
IPs | ```###.###.220.99```
GPU | Integrated
OS | Debian 13.  

Gandalf was set up according to the script laid out in https://github.com/CIF-Rochester/GateKeeper & the sript laid out in https://github.com/CIF-Rochester/print-server