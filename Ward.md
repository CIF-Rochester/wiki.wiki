Ward is our second non-DNS server we have connected to the 167 VLan.  It's primary purpose is to proxy Minecraft servers we host on-campus through port 80, to allow them to be accessed externally to the university, for alumni connections, or for breaks.  Many clubs, at this point in time, run Minecraft servers through us, and they are hosted on [[Normandy]] and [[Hosnian]].  It exists to offload work from [[Omega]], as when all of this was running on that server, it would run out of resources multiple times per day.  Though this could be optimized by modifying the workflow of how a minecraft server is set up, this was just as easy.  

## Hardware
Component | Specs
--- | ---
System | OptiPlex 780
CPU | Intel Core 2 Quad Q9650 @ 2.29 GHz
Cores/Threads | 4/4
RAM | 4x4GiB DDR3 (16 GB total)
Storage |160gb HDD
IPs | ```###.###.167.69```
GPU | Integrated
OS | Debian 13.  

## Setup
Ward is set up with SSLH and mc-router, per [[Setting up a Minecraft server with PufferPanel]].  Specifically, the "Setting up the CIF External to the University of Rochester Network Minecraft Server Management System™ (CEURNMSMS)" section, though minus the apache instance.  Ward can, in theory, act as a secondary web server, should we need it, though this is very much not needed at this point in time.  If CIF wishes to host another website, they should look at how to add a vhost to apache on [[Omega]].  