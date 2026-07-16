Costello is our fallback external DNS server (Sometimes in this wiki called our Secondary External DNS server), which gets its DNS information from [[Abbott]], which in turn gets its information from a hidden master [[Citadel]].  It replaced [[Talos]] for this purpose in January of 2026.  It is set up exactly how [[Setting Up a DNS Secondary (Slave)]] describes, in the latter-most portion of that document.  
It should not need much attention paid to it.  ~~Records may take up to 30 minutes to update on the external DNS servers.  If something must change immediately, you can restart [[Abbott]] to make it refresh its DNS records from [[Citadel]].  If it must also change in the secondary, you can restart Costello after restarting [[Abbott]]~~ This is no longer true.  DNS records propagate immediately as of S2026, on account of adding a NS record in [[Distress]]
If you need to edit a DNS record, please do so in [[Citadel]]. 


## Hardware
Component | Specs
--- | ---
System | OptiPlex 780
CPU | Intel Core 2 Quad Q9650 @ 2.29 GHz
Cores/Threads | 4/4
RAM | 4x4GiB DDR3 (16 GB total)
Storage | 500gb HDD
IPs | ```###.###.167.67```
GPU | Integrated
OS | Debian 13.  

## Install

Follow the guide laid out in [[Setting Up a DNS Secondary (Slave)]].  
Costello pulls its DNS data from [[Abbott]].  

## Known Issues

On January 26th, 2026, Costello had a rather strange issue, which was determined to be some faulty RAM.  The faulty RAM was destroyed and replaced, courtesy of CIF's Stash.  
  