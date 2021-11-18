Normandy is our main VM server. It hosts our website, one of our DNS and IPA servers, game servers, and any other services we wish to run in a VM. It was donated to CIF by IT in 2019.

## Hardware
Component | Specs
--- | ---
CPU | x2 Intel E5-2687W
Cores/Threads | 16/32
RAM | 8x16GB DDR3 ECC
Storage | 2x1TB HDD
RAID | RAID 1
IPs | eno1: `***.***.220.24`, enp7s0:`***.***.167.70`
GPU | None
OS | CentOS 8
PSU Count | x1

## Managing VMs
Our VMs run using QEMU and are managed using Virtual Machine Manager. There are two primary ways to access virt-manager.

### Method 1 (Prefered, Linux only) - X Forwarding

X Forwarding is a method of displaying a GUI on the client side of an SSH connection. Unfortunately, it is best used on Linux, but feel free to try on other OSs, but it will take some client side configuration.

* SSH into Normandy with a `-Y` flag after the IP/device name
* Example: `ssh user@normandy.domain -Y`
* call `sudo virt-manager`
* wait a few seconds, and Virt-Manager will open on your computer

If there is an error to the tune of `X11 connection rejected because of wrong authentication`,
run this command `export XAUTHORITY=$HOME/.Xauthority`.
### Method 2 - RDP

The second, and more universal method is to use RDP to access Normandy as a remote desktop. Using RDP can be found [here](rdp).

## Creating new VMs

TODO