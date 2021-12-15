Citadel is CIF's main IPA server. It handles account authentication and coordinates DNS records for servers

# Hardware
Component | Specs
--- | ---
CPU | x1 Intel X5570
Cores/Threads | 4/8
RAM | 4 GB DDR3 ECC
Storage | 2x144GB HDD
RAID | RAID 1
IPs | `***.***.220.31`
GPU | None
OS | CentOS 8

# Usage

## Accounts
Managing accounts for the IPA server can be found in the [[Lab Accounts|Lab-Accounts]] page.

## Adding a DNS record

Go to `citadel.cif.rochester.edu` and login to your lab account. Then, navigate to Network Services > DNS > DNS Zones. Click on `cif.rochester.edu`. Press the `Add` button, located on the right side of the screen. Fill out the `Record Name` field, `Record Type`, and any additional fields needed for the specific record type (for example, `IP Address` for an A record). Then press `Add`.

Note: The DNS record will not be publicly accessible immediately, in the past it has taken about 30 minutes for the DNS record to be visible on the public DNS servers ([[dantooine]] and [[taris]]).

For giving a hostname to a new server, perhaps `example.cif.rochester.edu` for `***.***.220.49`, follow the above steps to create a record named `example` with type `A` and IP address `###.###.220.49`.