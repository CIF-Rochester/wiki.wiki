Talos was CIF's Fallback (Secondary) Public DNS server.  It was a very short lived, and was only on for about 2-3 months between the end of 2025 and 2026.  It was discovered sometime in early 2026 that all DNS queries to it had been failing due to firewalld blocking any and all DNS requests (namely 2 days before being taken offline).  It was fully taken offline on January 26nd, 2026, and replaced by [[costello]]

## Hardware
Component | Specs
--- | ---
System | VM
CPU | N/A
Cores/Threads | 2/2
RAM | 4GB
Storage | Some (I think 60GB)
IPs | ```###.###.167.67```
GPU | Not Applicable
OS | Rocky Linux 9

## Installation
Talos was weird, and did all of the pulling of it's DNS records through dyndb-ldap.  This is not a very supported method, at least in Debain, so [[abbott]] and [[costello]] do it in an entirely different way.  Talos was set up as an exact replica of Eora, save for the fact that it is a VM.  The exact documentation for how [[eora]] and [[talos]] were set up has since been lost to time (The page didn't save) : (
For a modern guide on how to set up a DNS server, see [[Setting Up a DNS Secondary (Slave)]]

## Issues
If you are using Rocky Linux (Or any RHEL Distribute), remember to enable DNS in firewalld.  