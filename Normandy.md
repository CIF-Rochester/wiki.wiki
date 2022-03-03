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

Open Virtual Machine Manager. Press the button to create a new virtual machine.

1. Choose `Local Install Media` and press `Forward`
2. Choose an OS from the dropdown (if available) or click `Browse` and go to the `opt` directory to find OS images.
  - If the OS desired is not present, add the `.iso` file that you would like to install to `/opt`, then refresh the installer page.
3. If no OS is detected, uncheck "Automatically detect..." and type in an operating system in the search bar
4. Select Memory and CPUs. It's recommended to have Memory = 2048 * CPU, e.g. 4096 MiB Memory and 2 CPUs is good for many situations
5. Make sure to enable storage. 20 GiB is usually used for VMs that don't have any special storage requirements
6. Give the VM a name
7. For network, choose:
  - `eno1` in Bridge mode to make the server accessible across UR Connected networks
  - `enp7s0` in Bridge mode for DMZ access
8. Click `Finish` and go into the VM to follow the [[OS installation]] process