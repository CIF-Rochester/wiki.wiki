Ben is CIF's router. It handles DHCP leases for the 220 VLAN, including the ports on Anderson 3, and for the `192.168.1.***` internal network for the CIF's lab computers and printers. Ben does not interface with the 167 VLAN, as all devices are expected to be configured with a static IP. It is named after Ben Ackerman, a Tech Director who graduated in 2018 and who modernized many of the lab's services and streamlined much of our infrastructure. 

# Specifications
Component | Specs
--- | ---
Model | Ubiquiti EdgeRouter X
CPU | 880 Mhz ARM 
Cores/Threads | 2/2
RAM | 256MB DDR3
Storage | Small
RAID | N/A
IPs | `***.***.220.4`
GPU | None
OS | EdgeOS
PSU Count | x1

# Usage

Ben can only be detected when connecting from within the 220 VLAN.

There are two ways to access Ben: a web panel or via SSH. Most features can be accessed through the web panel, but some are restricted to the command line interface. Ben is the only server to not use authentication from our IPA server.

# Configuration

Ben handles two different DHCP networks: the internal NATed network on `eth1` and the 220 VLAN on `eth0`. For the 220 VLAN, only IPs between 51 and 247 are in the DHCP range as the rest are reserved for static IPs. The full network breakdown can be found on the [[Network Map]].

# History

The router was purchased in Fall 2019 and configured by Jack ('22) and Joshua Coppola ('22) to replace [[Frank]] and remove another 100 Mb bottleneck from the lab. Since its deployment, it has been largely forgettable -- a very good trait for a router.

This was the case until November 2025 when server failure exposed CIF networking charm, resulting in an almost 4 hour search for Ben's physical location.  The router was eventually found **inside** the bottom of the back-right column of the server rack.