Distress is CIF's fallback IPA server. Should [[Citadel]] be unreachable, Crucible handles authentication and internal DNS requests. It is a VM hosted on [[Normandy]]

Currently identifies itself as [[Crucible]]

# Specifications
Component | Specs
--- | ---
CPU | N/A
Cores/Threads | 2
RAM | 4 GB
Storage | 120 GB
RAID | N/A
IPs | `***.***.220.30`
GPU | None
OS | Rocky Linux 9
PSU Count | N/A

# Usage

When possible, make any changes to the IPA server on [[Citadel]] instead. Adding accounts and other actions can be flaky on Distress directly.