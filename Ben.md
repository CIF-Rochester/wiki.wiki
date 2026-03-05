I'm not going to edit this page much, to preserve some of the humor, the dedication, and to share of some of the... inaccuracies within the page.  

Exactly how Ben was set up is a bit of a mystery to myself, all things considered.  To the best of my knowledge, the Configuration section of this page, and indeed the usage page, simply did not reflect what Ben was doing towards the end of its life.  Namely, it was only serving DHCP to the 220 VLAN, and had not been serving a NATed network of any sort.  The exact way it was configured was lost to time, as was the password used to configure it.  It was serving [[citadel]] and [[crucible]] as its only DNS servers via DHCP, which we didn't realize until we had re-set up citadel without a DNS forwarder (Leading to a somewhat hilarious situation where individuals on the 3rd floor could only view CIF-hosted webpages, but not the wider internet).  

Once Ben was factory reset, we found its setup page to be... un-intuitive, to say the least of it.  In addition to being unable to really configure it, (And due to the fact that it's internal OS was derived from Debian 8), it was officially decommissioned in Fall of 2025, replaced by [[Websharp]] for DHCP purposes, which in turn was replaced by [[Korvax]] in Spring of 2026 for that purpose (And indeed, in serving the NATed networks for the lab machines).  

Despite how much I desired to kick Ben down a flight of stairs, it was decided that we should keep it, should we ever need a small router to serve one internal NATed Network for a temporary purpose.  (And indeed, because it is a relatively new device, all things considered).  



# Ben, as it was.  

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