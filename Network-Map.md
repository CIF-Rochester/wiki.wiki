## VLANs

CIF has 2 VLANs, one for the lab and floor and the other for a DMZ. The DMZ contains any services that need to be accessed by the broader internet, such as our DNS and website. All other servers, and all the ethernet ports on CIF's part of Anderson 3 are on the primary VLAN. The primary VLAN is made from the `###.###.220/24` subnet, which contains 254 usable IPs. The DMZ is on the `###.###.167/27` subnet, giving 30 usable IPs.

Below is a table with how our VLANs are used:
VLAN | Range | Use
--- | --- | ---
220 | 1-39 | Servers
220 | 40-49 | VMs hosted by CIF for non-CIF purposes.
220 | 50-247 | DHCP
220 | 248-255 | IT infrastructure
167 | 65 | IT infrastructure
167 | 66-95 | DMZ Servers

## Upstream DNS

DNS servers for the university can be found at `###.###.7.6`, `###.###.2.1`, `###.###.224.6`, and `###.###.16.189`. Be advised that this list is quite old and non-exhaustive. Our DNS should be used for most applications, and can be found at `###.###.167.66` and `###.###.167.67`.

## Network Infrastructure

The main network switch in the server rack is a 1 Gbps switch owned by IT. The main switch is where all of our servers plug into. This is connected to a 1 Gbps link that goes up to an identical switch that serves floor and provides our connection to the greater university and broader internet. Back in the lab, the main switch has a 1 Gbps link to our router ([[ben]]). [[ben]] provides DHCP to the 220 VLAN, as well as the internal network for lab machines. [[ben]] has a 100 Mbps link to the lab switch, where printers and the lab machines are plugged in. Our gateway is `###.###.220.250` for the main VLAN and `###.###.167.65` for the DMZ. DNS is provided by [[dantooine]] (`###.###.167.66`) and [[taris]] (`###.###.167.67`), with a hidden master hosted by [[citadel]] and [[crucible]].

## IP Map

### 220 VLAN

IP | Device | Purpose
--- | --- | ---
4 | [[ben]] | router & DHCP
11 | [[black mesa]] | Backup/File server
13 | [[hosnian]] | Member SSH-able Server
24 | [[normandy]] | VM server
30 | [[crucible]] | IPA fallback server
31 | [[citadel]] | IPA primary server
32 | [[gosha]] | Member accessible Storage Server
34 | [[immora]] | discord bot
37 | [[trantor]] | printer/print server
38 | [[fire]] | Anderson fire alarm server
39 | [[dos5]] | Auto-updater
134 | [[hal]] | card reader
139 | [[vulcan]] | public lab Linux computer
140 | [[risa]] | public lab computer for projector
141 | [[romulus]] | public lab Windows computer
142 | [[remus]] | public lab Windows computer
143 | [[illuminate]] | public lab Mint computer
144 | [[sangheili]] | public lab Ubuntu computer
145 | [[terminator]] | public lab terminal Ubuntu computer
146 | [[oscar]] | public lab Mac
248 | main switch?? | IT's switch, top of server rack
249 | floor switch?? | IT's switch, 2nd floor networking closet
250 | gateway | -

### 167 VLAN

IP | Device | Purpose
--- | --- | ---
65 | gateway | -
66 | [[dantooine]] | DNS primary
67 | [[taris]] | DNS fallback
68 | [[omega]] | website
70 | [[normandy]] | 2nd link to Normandy, for DMZ VMs