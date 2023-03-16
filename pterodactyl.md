**NOTE: Pterodactyl is not in a working state**, I ran into issues getting servers to run in the DMZ, so the system is in a weird state right now...Particularly, it's IP is `***.***.167.69`, overlapping with [[malachorv]], so do **not* start it.

Pterodactyl is CIF's game server, running https://pterodactyl.io. It is hosted as a VM on [[Normandy]].

# Hardware
Component | Specs
--- | ---
CPU | N/A
Cores/Threads | 8/8
RAM | 16 GB
Storage | 120 GB
RAID | N/A
IPs | `***.***.220.14` *Note: temporary until it replaces [[malachorv]]*
GPU | None
OS | Ubuntu 20.04 LTS

# Set-Up

Followed Pterodactyl installation guide for Ubuntu 20.04. Archived copy of the page as it appeared when the instructions were followed https://web.archive.org/web/20230316183820/https://pterodactyl.io/community/installation-guides/panel/ubuntu2004.html

Both the Panel and the single Wing are installed on this server.

# Places that the IP needs to be adjusted

- DNS records (A record for pterodactyl)
- Node allocations in the Admin panel

This section can probably be removed after the server is moved to `***.***.167.69`

# History

The previous game server, [[malachorv]], ran MultiMC to host Minecraft servers. This is a paid software with licenses limiting use to a finite and small number of servers. CIF has a license for a 2 server copy, which became a frustrating limit when we began hosting servers for other purposes than a single survival MC server.

Pterodactyl was suggested by another member when he heard of our issues with MultiMC.

> **Fun Fact!** The MultiMC server was created by a member named Jack. Coincidentally, the member to suggest Pterodactyl was a different person also named Jack.