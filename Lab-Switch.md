The Lab Switch is the one located on the shelves at the far right end of the [[Cage]]. It connects all the computers in the [[Lab]], as well as the printers, [[Lucifer]], and perhaps a couple of other things to the LAN side of [[Ben]], forming the lab network. It is a Cisco Catalyst 3548, and unlike the [[Main Switch]], this one does actually belong to CIF (it was donated by WXXI - via Ben Ackerman '18 - in 2017). This switch is limited to 100mb connection speeds, so don't expect gigabit. Since the [[Main Switch]] was upgraded by IT in the spring of 2019, an eventual plan is to replace this switch with something gigabit capable to increase throughput on the lab machines.

# Configuration
At this time, the only special configuration that has been done is basic customization (passwords, hostname, banner, etc.), and **setting ports 5 through 32 to have PortFast enabled**. Enabling PortFast tells the switch that these ports are simple connections to computers, and not to other switches and such, which allows it to connect them without waiting for Spanning Tree Protocol to converge. This significantly speeds up connection times and solves an issue where the FOG PXE OS's DHCP client would time out while waiting for the link to come up. Enabling this is done by running:
<pre> spanning-tree portfast
</pre>or, for short:

<pre> span portfast
</pre>on the Cisco IOS console, in the interface configuration **for each port** (yes, this gets incredibly tedious!).