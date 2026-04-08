Abbott is our primary external DNS server, which gets its DNS information from a hidden master, [[Citadel]].  It replaced [[Eora]] for this purpose in January of 2026.  It is set up exactly how [[Setting Up a DNS Secondary (Slave)]] describes.  
It should not need much attention paid to it.  Records may take up to 30 minutes to update on the external DNS servers.  If something must change immediately, you can restart Abbott to make it refresh its DNS records from [[Distress]].  
If you need to edit a DNS record, please do so in [[Distress]]. 


## Hardware
Component | Specs
--- | ---
System | OptiPlex 780
CPU | Intel Core 2 Quad Q9650 @ 2.88 GHz
Cores/Threads | 4/4
RAM | 2x4GiB DDR3 (8 GB total)
Storage | 160gb HDD
IPs | ```###.###.167.66```
GPU | Integrated
OS | Debian 13.  

## Install

Follow the guide laid out in [[Setting Up a DNS Secondary (Slave)]].  
Abbott allows it's BIND data to be pulled from by [[Costello]].  