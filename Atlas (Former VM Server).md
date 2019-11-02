This is about Atlas's previous life as a VM server that was supposedly
less processor-intensive than [[Sunstorm]]. For info
on what Atlas is doing now, see [[Atlas]].

Setup
-----

### Debian OS Setup

Boot into a 64-bit Debian installation media. Configuration options not
explicitly stated here should be intuitive.

-   When asked to load missing firmware, do the following before
    selecting "Yes"
    -   Download the appropriate tarball of the firmware-bnx2 package
        from
        <https://packages.debian.org/search?suite=default&section=all&arch=any&searchon=names&keywords=firmware-bnx2>
    -   Extract it to the root directory of a USB drive
    -   Insert the USB drive and select "Yes"
-   The installer claimed it could not find a default route for
    connecting to the internet
    -   Select "no" when asked about continuing without a default
        route
    -   Select "Configure the network manually"
    -   IP Address: `128.151.220.20`
    -   Netmask: `255.255.255.0`
    -   Gateway: `128.151.220.250`
    -   Nameserver: `128.151.220.32 128.151.220.31 8.8.8.8` (only the
        first three will be put in `/etc/resolv.conf`)
-   Hostname: `atlas`
-   Domain Name: `cif.rochester.edu`
-   Partition Disks
    -   Select "Guided - use entire disk and set up LVM"
        -   Select the drive to use
        -   Select "All files in one partition"
-   Software Selection
    -   Select only SSH Server and Standard System Utilities
-   Install the GRUB boot loader on a hard disk
    -   Install GRUB to the master boot record

You may also want to try [[Kerberizing
Linux]] on this machine.

### Xen Domain 0 Setup

Install Xen.

```
apt-get install xen-linux-system
```

To prioritize booting into Xen, run the following:

```
dpkg-divert --divert /etc/grub.d/08_linux_xen --rename /etc/grub.d/20_linux_xen
update-grub
```

Edit `/etc/network/interfaces` and add the following:

```
auto xenbr0
iface xenbr0 inet static
  bridge_ports eth1
  address 128.151.220.20
  netmask 255.255.255.0
  network 128.151.220.0
  broadcast 128.151.220.255
  gateway 128.151.220.250
  # dns-* options are implemented by the resolvconf package, if installed
  dns-nameservers 128.151.220.31 128.151.220.32 8.8.8.8
  dns-search cif.rochester.edu
```

Edit `/etc/default/grub` and add the following:

```
GRUB_CMDLINE_XEN="dom0_mem=512M"
```

Edit `/etc/xen/xend-config.spx` and add the following:

```
(dom0-min-mem 512)
(enable-dom0-ballooning no)
```

Prevent the system from ever going to sleep by disabling `acpid`

```
service acpid stop
insserv -r acpid
```

