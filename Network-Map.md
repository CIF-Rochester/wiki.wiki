## VLANs

CIF has 2 VLANs, one for the lab and floor and the other for a DMZ. The DMZ contains any services that need to be accessed by the broader internet, such as our DNS and website. All other servers, and all the ethernet ports on CIF's part of Anderson 3 are on the primary VLAN. The primary VLAN is made from the `###.###.220/24` subnet, which contains 254 usable IPs. The DMZ is on the `###.###.167/27` subnet, giving 30 usable IPs.

Below is a table with how our VLANs are used:
VLAN | Range | Use
--- | --- | ---
220 | 1-100 | Servers
220 | 100-247 | DHCP
220 | 248-255 | IT infrastructure
167 | 65 | IT infrastructure
167 | 66-95 | DMZ Servers

## Upstream DNS

DNS servers for the university can be found at `###.###.7.6`, `###.###.2.1`, `###.###.224.6`, and `###.###.27.5`.  ~~Be advised that this list is quite old and non-exhaustive.~~ This list was up-to-date as of S2026, when surprisingly, only `###.###.16.189` was found to be out of service.  Our DNS should be used for most applications, and can be found at `###.###.167.66` and `###.###.167.67`.


## Network Infrastructure

The main network switch in the server rack is a 1 Gbps switch owned by IT. The main switch is where all of our servers plug into. This is connected to a 1 Gbps link that goes up to an identical switch that serves floor and provides our connection to the greater university and broader internet. Back in the lab, the main switch has a 1 Gbps link to our router ([[korvax]]). [[korvax]] provides DHCP to the 220 VLAN, as well as four internal networks, one for the [[Roundtable]] (`$$$.$$$.1.0/24`), one for the general lab machines (`$$$.$$$.2.0/24`), one for the older lab computers (`$$$.$$$.3.0/24`), and one for the MacStack (`$$$.$$$.4.0/24`).  [[Valor]] serves `$$$.$$$.5.0/24` For Netbooting the Sun SPARCstations, NAT, DHCP, and Netbooting.  [[Hosnian]] serves 3 internal networks, one for internal VMs (`$$$.$$$.8.0/24`), one for External CIF VMs and Containers (`$$$.$$$.253.0/24`), and one for external non-CIF VMs and containers (`$$$.$$$.254.0/24`).  Gandalf serves `$$$.$$$.7.0/24`, for the purpose of printing to a network printer.  `$$$.$$$.6.0/24` also exists, For an internal heartbeat between [[Korvax]] and [[Jeorg]].  

[[Korvax]] is connected via a gigabit link to Roundtable, via a switch inside the secondary rack.  
[[Korvax]] is connected via a gigabit link to the lab machines, via a dummy switch on the bottom of red shelf. 
[[Korvax]] is also connected via a 100 mbps link to the older lab machines [[Turbo]] [[Sonic]] and the SparcStation 10, via a fast ethernet switch located beneath the Silicon Graphics Indigo, immediately beside the SparcStation.     
[[Korvax]] is connected to a gigabit switch, stored in the back of the primary rack, which provides a gigbit link to [[Hosnian]], and some VMs and Containers. This network was previously used for the MacStack.  

Our gateway is `###.###.220.250` for the main VLAN and `###.###.167.65` for the DMZ. 
Some of The internal networks have a gateway located at,  `$$$.$$$.1.1`, `$$$.$$$.2.1`, `$$$.$$$.3.1`, `$$$.$$$.4.1`, `$$$.$$$.5.1`, `$$$.$$$.8.1`, `$$$.$$$.253.1`, and `$$$.$$$.254.1` respectively.  `$$$.$$$.6.1` and `$$$.$$$.7.1` do not have gateways, by design.  
DNS is provided by [[abbott]] (`###.###.167.66`) and [[costello]] (`###.###.167.67`), with a hidden master hosted by [[distress]] and [[liability]].  Internal Machines should use the hidden masters as their primary two DNS Servers (`###.###.220.29` & `###.###.220.28`)

## IP Map

### 220 VLAN
100 - 247 is DHCP

IP | Device | Purpose
--- | --- | ---
2 | [[korvax]] | Router, DHCP server, status page, and autoupdater!
3 | [[guinevere II]] | Roundtable's Login Node
5 | [[jeorg]] | Router, DHCP server!
12 | [[hermes-vm]] | Mail Server
13 | [[hosnian]] | VM/Container Server
14 | [[mc-hammer]] | Dedicated Minecraft Server (Orientation, and beyond)
15 | [[grej]] | Lab Access Portal, Applications Portal, Panel, etc.  
20 | [[sentinel-vm]] | Checkmk monitoring vm
24 | [[normandy]] | Minecraft Server Node
28 | [[liability]] | IPA fallback server
29 | [[distress]] | IPA primary server
32 | [[lal]] | NFS storage server
37 | [[curly]] | Display computer (FreeBSD)
38 | [[larry]] | Display computer (OpenBSD)
39 | [[moe]] | Display computer (NetBSD)
40 | [[statler]] | Learning Server (For Tech Seminars)
41 | [[waldorf]] | URSGA Inventory management (ursgdash)
69 | [[treebeard]] | Scripts : )
98 | [[Gordon]] | Water Watch & Summer Access management
99 | [[gandalf II]] | Card Reader/Print Server
248 | main switch?? | IT's switch, top of server rack
249 | floor switch?? | IT's switch, 2nd floor networking closet
250 | gateway | -

### 167 VLAN
No DHCP

IP | Device | Purpose
--- | --- | ---
65 | gateway | -
66 | [[abbott]] | DNS primary
67 | [[costello]] | DNS fallback
68 | [[omega]] | website
69 | [[eta-vm]] | Secondary Web Server
70 | [[Debian]] | Debian Mirror (Also known as Mirror internally)
71 | [[hosnian]] | VM/Container Server.  
73 | [[grej]] | Lab Access Portal, membership applications portal, panel, etc.  
74 | [[VGer]] | VM server, router, http proxy for uofr.club
75 | [[Pigeon]] | Mail Server
76 | [[Craftymccraftface]] | Minecraft Server System

### Internal Network 1 (Roundtable)
10- 75 is DHCP

IP | Device | Purpose
--- | --- | ---
1 | [[korvax]]/[[jeorg]] | Router/Gateway Virtual IP
2 | [[guinevere II]] | Login Node
5 | [[jeorg]] | Router/Gateway
6 | [[korvax]] | Router/Gateway
99 | [[merlin II]] | GPU Node
100 | [[arthur]] | CPU Node Controller
101 | [[Yvain the Bastard]] | CPU Node 
102 | [[Claudin]] | CPU Node 
103 | [[Dinadan]] | CPU Node 
104 | [[Bagdemagus]] | CPU Node 
105 | [[Gingalain]] | CPU Node 
106 | [[Aglovale]] | CPU Node 
107 | [[Brunor]] | CPU Node 
108 | [[Elyan the White]] | CPU Node 
109 | [[Galehault]] | CPU Node 
110 | [[Cador]] | CPU Node 
111 | [[Daniel von Blumenthal]] | CPU Node 
112 | [[Calogrenant]] | CPU Node 
113 | [[Bedivere]] | CPU Node 
114 | [[Constantine]] | CPU Node 
115 | [[Esclabor]] | CPU Node 
116 | [[Erec]] | CPU Node 
117 | [[Ector]] | CPU Node 
118 | [[Gareth]] | CPU Node 
119 | [[Feirefiz]] | CPU Node 
120 | [[Gaheris]] | CPU Node 
121 | [[Caradoc]] | CPU Node 


### Internal Network 2 (Lab Machines)
10 - 100 is DHCP.  
Linux devices increment from 100, while Windows devices decrement from 255.  Macintosh Machines are to be placed in the middle of that range.  

IP | Device | Purpose
--- | --- | ---
1 | [[korvax]]/[[jeorg]] | Router/Gateway Virtual IP
2 | [[steve]] | Wireless Access Point
3 | [[Labesquire]] | AD Server
5 | [[jeorg]] | Router/Gateway
6 | [[korvax]] | Router/Gateway
101 | [[protoss]] | Public Access Linux Machine
102 | [[Horta]] | Public Access UNIX Machine
103 | [[Lazar]] | Public Access Linux Machine
104 | [[Tau]] | Public Access Linux Machine
177 | [[oscar]] | Public Access MacOS Machine
251 | [[Sangheili]] | Public Access Windows Machine
252 | [[Illuminate]] | Public Access Windows Machine
253 | [[romulus]] | Public Access Windows Machine
254 | [[remus]] | Public Access Windows Machine

### Internal Network 3 (Old/Vintage Lab Machines)
10 - 100 is DHCP

IP | Device | Purpose
--- | --- | ---
1 | [[korvax]]/[[jeorg]] | Router/Gateway Virtual IP
5 | [[jeorg]] | Router/Gateway
6 | [[korvax]] | Router/Gateway
101 | [[turbo]] | Gateway 2000 486DX-33V (Windows)
101 | [[Toaster]] | Gateway 2000 486DX-33V (Debian)
200 | [[valor]] | SPARCstation Netboot Server

### Internal Network 4 (MacStack)
10 - 100 is DHCP

IP | Device | Purpose
--- | --- | ---
1 | [[Korvax]]/[[Jeorg]] | Router/Gateway Virtual IP
5 | [[jeorg]] | Router/Gateway
6 | [[Korvax]] | Router/Gateway
8 | [[theta-vm]] | Tertiary Web Server (Internal)
9 | [[eta-vm]] | Secondary Web Server (External)
10 | [[Hosnian]] | VM/Container Server
50 | [[requests-vm]] | VM for the Roundtable Requests system (Temp IP)
100 | [[autoupdater-ct]] | Container for part 1 of the autoupdater (Internal Systems)
101 | [[Primemaster]] | Prime finder and checker.  
102 | [[sentinel-vm]] | Checkmk Monitoring vm (so it can access other subnets)
103 | [[useradd_vm]] | VM for part of the Applications system and the Panel System.  

### Internal Network 5 (Netbooting Subnet)
10 - 100 is DHCP

IP | Device | Purpose
--- | --- | ---
1 | [[Valor]] | Netboot server, dhcp, etc.  
101 | [[Balrog]] | Sparcstation Netboot!
102 | [[Boromir]] | Sparcstation Netboot!
50 | Reserved, 

### Internal Network 6 (Heartbeat)
No DHCP

IP | Device | Purpose
--- | --- | ---
5 | [[Jeorg]] | Heartbeat pulse for DHCP Failover
6 | [[Korvax]] | Heartbeat pulse for DHCP Failover

## Internal Network 7 (Printing)
IP | Device | Purpose
--- | --- | ---
1 | [[Gandalf II]] | Card Reader/Print Server
100 | [[Clunk]] | HP Printer that need to be networked for reasons.  

## Internal Network 8 (Internal VMs/Containers)
IP | Device | Purpose
--- | --- | ---
1 | [[Hosnian]] | VM/Container Server. 
8 | [[theta-vm]] | Tertiary Web Server (Internal)
9 | [[eta-vm]] | Secondary Web Server (External)
100 | [[nauticock-ct]] | Container for the Nauticock Discord Bot.  
101 | [[autoupdater-ct]] | Container for part 1 of the autoupdater (Internal)   
102 | [[soap-ct]] | Container for the Student Organization Account for Printing application and management system.  

## Internal Network 254 (Non-CIF, external VMs/Containers)
IP | Device | Purpose
--- | --- | ---
1 | [[Hosnian]] | VM/Container Server.  
9 | [[eta-vm]] | Secondary Web Server
101 | [[milk3-vm]] | VM handling MIF's Website. 
102 | [[ursgdash-ct]] | Container handling URSGA's Library Management System.  


## Internal Network 253 (CIF, external VMs/Containers)
IP | Device | Purpose
--- | --- | ---
1 | [[Hosnian]] | VM/Container Server.  
9 | [[eta-vm]] | Secondary Web Server
100 | [[panel-ct]] | Container for the new CIF Panel.  
101 | [[fire-ct]] | Container for the Fire Website. 
102 | [[autoupdater-167-ct]] | Container for part 2 of the Autoupdater (External systems) 
103 | [[userpages-vm]] | Web server for User Webpages, hosted by CIF.  
104 | [[applications-ct]] | Container for lab access requests. 
105 | [[webring-ct]] | Container for the Student Tech Fan Club Webring
106 | [[useradd-vm]] | Helper VM for applications and panel.  This IP is probably temporary. 
108 | [[uofr2-vm]] | uofr.club
200 | [[ranked-choice-ct]] | A simple container for Ranked Choice Voting

## Internal Network 252 (uofr.club purposes)
IP | Device | Purpose
--- | --- | ---
1 | [[VGer]] | VM server, router, http proxy
10 | [[Guinan]] | Primary Authentication VM for uofr.club, also known as auth
11 | [[Riker]] | Secondary Authentication VM for uofr.club, also knwon as auth2
20 | [[Keiko]] | Web Server for uofr.club, replacing [[uofr2-vm]]
21 | [[Miles]] | Secondary Web Server for uofr.club.  

## Internal Network 251 (Minecraft)
IP | Device | Purpose
--- | --- | ---
1 | [[Craftymccraftface]] | Router, pufferpanel host.  
101 | [[multicrafthd]] | Minecraft Server Node
102 | [[bloxdio]] | Minecraft Server Node
103 | [[blockcrazycraftworld]] | Minecraft Server Node
104 | [[craftfunpartyschoolgame]] | Minecraft Server Node

 