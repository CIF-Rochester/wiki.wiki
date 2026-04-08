Waldorf is, in terms of specs, identical to [[Statler]].  Collectively, both of these servers are known as the "Mac Stack", since they sit in a stack atop the secondary rack.  Waldorf is, at this point in time (Spring 2026), unallocated, unpingable, and un-ssh-able. 

## Hardware
Component | Specs
--- | ---
System | Mac Mini 3,1
CPU | Intel Core 2 Duo P8400 @ 2.26 GHz
Cores/Threads | 2/2
RAM | 2x2GiB DDR3 (4 GB total)
Storage | 300gb HDD
IPs | ```###.###.220.41```
GPU | Nvidia GeForce 9400
OS | Debian 13.  

## Installation
The installation of Waldorf was a bit funky.  For some reason, it didn't want to install Debian 13 directly, so we installed Debian 8, then updated it till we got to Debian 13.  This would likely explain the inability to ping it, though from it, you are able to interact with the outside world.  
