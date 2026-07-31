Arthur is the controller node for Roundtable's CPU SLURM cluster.  In accordance with Roundtable's naming scheme, it was dubbed "Arthur", after King Arthur Pendragon, the head of the knights of the Roundtable.  

## Hardware
Component | Specs
--- | ---
Model | Dell OptiPlex 7060
CPU | Intel Core i7-8700 (12) @ 4.60 GHz
Cores/Threads | 6 Cores, 12 Threads
RAM | 16 GB DDR4
Storage | 500GB SATA drive.  
IP | eno1: `$$$.$$$.1.100`
GPU | AMD Radeon R7 200 Series
GPU | Intel UHD Graphics 630 @ 1.20 GHz
OS | Debian 13

## Installation

Arthur is set up as a SLURM controller.  Please follow [[Setting up a SLURM controller]] for information on how to set it up.  

## Special bits about Arthur specifically?

Most of the Optiplexes (Optiplus?) that CIF owns from this generation (those that are presently in use for Roundtable in particular) are identical, though not identical to [[Arthur]].  [[Arthur]] and [[Zeta]] have slightly better processors than those, which should be noted.  

Arthur has a custom MOTD, to welcome users.  This is subject to change, for no other reason other than why not!

```
   (             )    )             
   )\    (    ( /( ( /(    (   (    
((((_)(  )(   )\()))\())  ))\  )(   
 )\ _ )\(()\ (_))/((_)\  /((_)(()\  
 (_)_\(_)((_)| |_ | |(_)(_))(  ((_) 
  / _ \ | '_||  _|| ' \ | || || '_| 
 /_/ \_\|_|   \__||_||_| \_,_||_|   

Welcome to Arthur, Roundtable's CPU node Controller!
Brought to you by the Computer Interest Floor
    ____              _____  
U /"___|    ___     |" ___| 
\| | u     |_"_|   U| |_  u 
 | |/__     | |    \|  _|/  
  \____|  U/| |\u   |_|     
 _// \\.-,_|___|_,-.)(\\,-  
(__)(__)\_)-' '-(_/(__)(_/  

```