This page was copied from the old wiki on [[rhelp]]. It looks pretty out of date, but should still be useful.


Here lies the documentation about CIF's network

## IP Configuration
CIF has been delegated the `###.###.220/24` subnet. Our gateway is `###.###.220.250`. CIF is able to assign IP addresses 1-247,251-254. Currently, IP addresses <50 are reserved for static assignment to servers. IP addresses >=240 are reserved for network infrastructure. University-provided DNS is available at `###.###.7.6`, `###.###.2.1`, `###.###.224.6`, `###.###.16.189`. CIF servers should allow outgoing transfers of zones cif.rochester.edu and `###.###.220/24` to these servers so that they can keep updated about CIF nameservers allowing proper transversal of the DNS tree. NB: we do not list the UofR servers in our NS list.

## Switch infrastructure
We have 2 Cisco 3550 switches -- one on Anderson 2 serving CIF Floor (`###.###.220.249`), and one in the cage in the lab (`###.###.220.248`). The two switches are both single-vlan (vlan1) and connected by a 1000Mbps link. Our uplink to the rest of the university (and the world) is from port 1 (100Mbps) on the floor switch.

CIF also uses a Cisco 2900XL switch to handle traffic within the lab. The switch is partitioned into several vlans. Vlan 243 (CIF) is connected to CIF's public connection (vlan 1 on the Cisco 3550s). 243 is the native vlan on ports 1-5. vlan 775 (PRN) handles CIF printers. It is native on ports 6,7,8. vlan 522 (LAB) is where lab user machines are connected. It is native on ports 9-24. Ports 1-5 also support 802.1q vlan encapsulation, and can access any vlan if supported by the OS of the connected computer. (Phoenix uses this feature to act as a "router on a stick".)

### Rate Limiting
Except for a few ports on the lab switch, all ports are upload rate-limited. Specifically, IPv4 traffic destined for not-on-campus IP addresses is limited to 1536Kbps. On-campus IP addresses are defined as `128.151/16`, `192.5.53/24`, `199.89.214/24`, and `172.16/20`. This means that any other IPv4 address (even in `10/8` or `192.168/16`) is considered to be off-campus, and is subject to rate-limiting. The ports that are exceptions to this rate limiting policy are ports 1-7 on the lab switch. Therefore, public-facing servers should, whenever possible, be plugged in to one of these ports. Whenever possible, CIF member computers should not be plugged into one of these ports.
### DHCP Snooping
To prevent rogue DHCP servers on the CIF network, only lab ports 1-4 are privileged to send DHCP responses. All other ports will discard DHCP responses. The [3550] switches also records these DHCP assignments, and could be programmed to disallow packets from IP addresses not assigned by DHCP.
## Port map
As information is gained about what devices are plugged into what ports (and room vs. port assignments for the floor switch), the table below should be created/filled in.

Switch|Port|Device/Room|Notes
----|----|----|----
Lab|1|Phoenix or Blizzard, I'm not sure|Uncapped & DHCP privileged 
Lab|2|?|Uncapped & DHCP privileged
Floor|20?|341|Port 0/20: might be port 20 or 21 as labeled