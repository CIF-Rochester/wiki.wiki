Leslie was beamed down to a hostile planet, and promptly killed in the line of duty (It was migrated to [[Hosnian]]) on November 5th, 2026.  The computer is still up, but this is not expected to be the case for long.  

Leslie is a Temporary DMZ VM server, meant to host websites for non-CIF organizations.  It was named after a Redshirt in Star Trek.  Previously, the hard was serving a role as a CPU node in Roundtable (Namely, [[Agravain]], if I do so recall).  

Presently, it holds one VM [[Milk2]], which hosts the website for the Music Interest Floor (MIF)

## Hardware
Component | Specs
--- | ---
System | Dell OptiPlex 7050
CPU | Intel(R) Core(R) I7-6700 @ 4 GHz GHz
Cores/Threads | (4/8)
RAM | 16 GB DDR5
Storage | 250GB SATA SSD drive.  
IP | br0: ###.###.167.71
GPU | AMD Radeon R7 200
OS | Debian 13

## Installation.  

Install Debian as you normally would, with the standard cifadmin account.  Of note, is that the DMZ does not have a DHCP server on it, by design.  You will have to let the DHCP step of the Debian installer fail, then select a manual IP.  Make sure to install SSH server.  

Please note the following fact about DMZ servers:  You can only SSH into them from devices on the 220 VLAN, be that by firstly SSH-ing into a CIF server, or by directly SSHing in the lab.  

You will have to install a few things after the standard installation, to get VMs working.  
```
sudo apt-get install bridge-utils qemu-kvm libvirt-daemon-system virtinst resolvconf apache2 virtiofsd libvirt-clients
```

### Networking

After these things have been installed, we need to set up our interfaces file to get a static IP on a bridge interface, so our VMs can have their own IPs on the DMZ.  

```
sudo nano /etc/network/interfaces
```

```
# This file describes the network interfaces available on your system
# and how to activate them.

source /etc/network/interfaces.d/*

# Loopback
auto lo
iface lo inet loopback

# Physical NIC attached to bridge
allow-hotplug enp0s31f6
iface enp0s31f6 inet manual

# Bridge interface
auto br0
iface br0 inet static
    address ###.###.167.71/27
    gateway ###.###.167.65
    dns-nameservers ###.###.167.66 ###.###.167.67 1.1.1.1
    dns-search cif.rochester.edu

    bridge_ports enp0s31f6
    bridge_stp off
    bridge_fd 0
    bridge_maxwait 0
```

Of course, after doing this, restart the networking service: 

```
sudo systemctl restart networking
```

### VM Setup.  

When it comes to setting up VMs, you first need to enable libvirtd
```
sudo systemctl enable --now libvirtd
```

Even though the standard we have is to run and handle VMs as root, it is nonetheless still worthwhile having the ability for a given user to create VMs as need be.  
```
sudo usermod -aG libvirt,kvm $USER
```

We want a number of our VMs to run Debian (Since it's the Standard server OS for CIF), so we need to download a Debian NetInstall Disk.  I like like creating a new /iso folder to house these, just so it's standardized. 

```
sudo mkdir -p /iso
```
```
sudo chmod 777 /iso
```
```
cd /iso
```

The present version of Debian as of writing this page, And the one they are making NetInstalls for, is Debian 13.7.0.  It is very likely that this will change, so go to https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/, and scroll down to the bottom to see the present NetInstall version, and change the following command accordingly.  
```
wget https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.7.0-amd64-netinst.iso
```

In order to create a VM, you will first need to create a Virtual Disk for it.  40 GB is a fairly good size for most things.  Of course, with the following command, replace "VM_NAME" with the name of the VM you plan on making.  
```
qemu-img create -f qcow2 /var/lib/libvirt/images/VM_NAME.qcow2 40G
```
Once you've created the virtual disk, you will need to install Debian to the Virtual Machine!  You can install Debian through a serial interface, interestingly enough.  The install via this method is functionally identical to the standard Debian install.  Make sure to install SSH Server, since you will not be able to easily interact with the VM directly without SSH.  

Of course, change VM_NAME to your VM Name in the following command.  
```
sudo virt-install \
  --name VM_NAME \
  --ram 4096 \
  --vcpus 4 \
  --disk path=/var/lib/libvirt/images/VM_NAME.qcow2,size=40 \
  --os-variant debian12 \
  --network bridge=br0,model=virtio \
  --graphics none \
  --console pty,target_type=serial \
  --location /iso/debian-13.7.0-amd64-netinst.iso \
  --extra-args "console=ttyS0"
```

Once Debian is installed, it will reboot, showing you a grub screen, which it will pass through.  It will then appear to hang at loading ramdisk.  It is worth mentioning that it is NOT hanging at this venture.  Linux, by default, switches serial interfaces for display to a more standard TTY for display on a more modern machine.  To get out of this, press the following keybind:  

```
ctrl + ]
```

Then, **su as root**, and mark the VM you just created as autostarting. 
 
```
virsh autostart VM_NAME
```

## VM Management Guide.  

There are a few commands that might be important to managing, editing, starting, and stopping VMs.  Remember, that, at CIF, we run these VMs as root.  So, make sure to su as root for these commands to be prevalent.  

To list all VMs running by the present user.  
```
virsh list --all
```

To Start a VM, 
```
virsh start VM_NAME
```

To Gracefully shutdown a VM, 
```
virsh shutdown VM_NAME
```

To non-gracefully shutdown a VM
```
virsh destroy VM_NAME
```

To mark a VM as autostarting, 
```
virsh autostart VM_NAME
```

If you fix the console for Debian to display via TTYS0, you can use the following command.  Since the VMs we create have SSH on them, and are connected to the wider internet, we never bothered with that step.  
```
virsh console VM_NAME
```

To exit that console, type out the following keybind: 
```
ctrl + ]
```

To edit the xml file for the VM

```
virsh shutdown VM_NAME
virsh edit VM_NAME
```

## Present VMs.  

VM | Purpose
--- | ---
[[Milk2]] | MIF Web Server.  

