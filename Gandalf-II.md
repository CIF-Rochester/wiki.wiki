Gandalf II is the computer that is connected to the swipe system for the lab.  It is connected to an Arduino, which reads data from a card swiper, and determines if a user can swipe in via LDAP with [[Distress]]. [[Gandalf II]] was installed to replace it's predecessor [[Gandalf]] (Which in turn replaced [[hal]], when we needed a computer with a secondary Network Card, to converse with [[clunk]]

The hardware itself was previously used as [[Eora]], as it was what we had floating around at the time.  It's large, but meets our one requirement of needing a PCI slot, to handle a second network card (As we only had fast ethernet PCI cards at the time).  

## Hardware
Component | Specs
--- | ---
System | OptiPlex 9020
CPU | Intel(R) Core(TM) i5-4590 @ 3.70 GHz
Cores/Threads | 4/4
RAM | 2x4GiB DDR3 (8 GB total)
Storage | 160gb HDD
IPs | ```###.###.220.99```
GPU | AMD Radeon R7 200 Series
OS | Debian 13.  

Gandalf was set up according to the script laid out in https://github.com/CIF-Rochester/GateKeeper, the script laid out in https://github.com/CIF-Rochester/print-server, and the script laid out in https://github.com/CIF-Rochester/print-server-org.  

It has a database, as a consequence of those scripts, to which is referenced by [[panel-ct]], which handles the number of printing points that users have at any given time.  