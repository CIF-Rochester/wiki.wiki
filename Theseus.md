Theseus was officially decommissioned in Spring 2026, with its original purposes (Auto Updater, Status Page) being taken over by [[Korvax]].  After a tumultuous life, in which it had a tendency to overheat burn itself out, then cause a kernel panic, it was decided to decommission it.  Though, we still have the parts to fix it, and indeed maintain it, it was decided that we had better servers to utilize (And, indeed, it is *barely* x86_64 compatible, being from the first generation of those computers.  Though this architecture will probably always be supported, this does create some... weirdness, shall we say)  Theseus was kept for the unlikely scenario in which it is needed, for it is technically a "functional" computer.  

Theseus is one of the servers we had received via donation (in Fall 2025) from John Lonniville and Rey Teng, courtesy of the University of Rochester Chemistry Department and University IT.  Formally known as Arde, the cluster node which Theseus was originally from contained 20 dual core AMD Opteron Blade servers, identical to Theseus in nearly every way.  To be frank, these computers, while functional, are somewhat loud and impractical to use on a daily basis in the lab, so they mostly serve as spare parts.  The chassis and switch that this cluster node came with are very much in use, holding [[roundtable]] [[lal]] and [[Theseus]]

In theory, we have a nearly infinite supply of parts for Theseus, to allow for its operation for many years to come.  It is thusly named for the ability to be replaced in its entirety whilst still containing identical components.  


Thesus is currently doing the tasks of [[Dos5]] (Auto updater), whilst also serving as a monitor for all our servers on http://status.cif.rochester.edu  It is set up via LDAP to only be able to be logged in if they are a board member or system administrator.  

## Hardware
Component | Specs
--- | ---
System | IWill??  Western Scientific server.  
CPU | 2xAMD Opteron 246 @ 2.00 GHz 
Cores/Threads | 2/2
RAM | 8x1GiB DDR (8 GB total)
Storage |230gb HDD
IPs | ```###.###.167.69```
GPU | Integrated (AMD Rage XL PCI)
OS | Debian 13.  

## Setup.  
Thesus is Kerberized and is automounted.  It is set up with Debian 13 in compliance with [Setting up a new Server](https://github.com/CIF-Rochester/wiki/wiki/Setting-up-a-new-Server)
The metrics agent which works on Theseus is custom-written for us, and should basically just be a python script and an nginx install.  (Apache could in theory work as well, but was not, since it's predecessor used nginx as well).  
Ehren can describe how this works in more detail.   

Be very careful if you have to take Theseus out.  It's set up... specially.  You'll see if/when you get there.  
