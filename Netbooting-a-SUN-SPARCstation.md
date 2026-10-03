Welcome to the guide on how to diskless Netboot a Sun SPARCstation!  This particular procedure was designed around diskless netbooting NetBSD 11 on a SPARCstation 10, for it was what we had on hand.  This process should work on neigh all sun4m machines (And, much of this wiki page beyond that scope).  

# Time to begin!  : )

## An Operating System
First things first, you will need to acquire a copy of an OS that will run on 32 bit SPARCstations.  Due to the fact that these have not been manufactured in neigh on 30 years, you have limited options.  I'd recommend NetBSD, for it is basically the only that still supports sparc32, and is the easiest to work with than many of its alternatives.  

### A note on Linux...
Linux versions that support 32 bit SPARC are limited (Especially since the Linux Kernel dropped support back in 2023 for the architecture), so you are effectively limited to Debian 4 (Released in 2007, and EOLd in 2010, Aurora SPARC Linux (Which has not had an update since 2007), and Red Hat Linux 6.2 (Not RHEL, and also from 2000). 
So, in effect, you are quite limited when it comes to choices in the first place.  
Beyond that fact, Linux distributions from this era on this platform make use of the "SILO" bootloader.  A marvel of computer science for it's time, to be sure, but very... antiquated.  Though technically able to be served via TFTP, there seems to be a little error when it comes to doing this in practice, where it does not request the appropriate silo.conf file (Which was confirmed via tcpdump).  Consequently, telling SILO where the kernel is, and how to get it is very much impossible.  
Alternatively, you can bypass SILO, if you take the linux kernel, uncompress it, then convert it to an a.out binary for SPARC, then serve that via TFTP, which mostly works, but is missing access to the initrd ramdisk, so won't have access to NFS, and will consequently kernel panic.  In theory an application called "piggyback" can resolve this, but it seems to be very antiquated, and has not been tested by us for this purpose.  
So, all-in-all, Netbooting Linux is... difficult, and comes with limited benefit.  You can try it, if you so desire, however.  If it works, please let us know how!  (I've spent many moons wrestling with this problem...)

### A note on SunOS.  
SunOS was the operating system that our SPARCstations likely originally used, as it was the one SUN produced and maintained.  Although this is cool, it's a very antiquated operating system, with no modern comforts.  It is as bare-bones as one can get when it comes to operating systems, and requires quite a bit of extra setup beyond what NetBSD needs.  In particular, since SunOS predates DHCP, it has to use a program called Bootparamd.  Unfortunately, a bug exists in Bootparamd (Unless you are on Debian on i686/i386 prior to Debian 9, in which case the bug does not exist), which makes the server not server the proper information.  This has not been tested on NetBSD, so it is possible it will work properly there, but a note of caution is warranted when it comes to SunOS.  

### So, this leaves NetBSD
NetBSD is a great operating system.  If you're thinking of having some fun, try it!  It supports pretty much everything since the Vax 11/780 was released (Including our humble Sun SPARC), and just kind of... works.  


## So, presuming you've chosen NetBSD...
You can download NetBSD for SPARC here: https://wiki.netbsd.org/ports/sparc/.  

Once you grab that ISO image, you will need to emulate a SPARCstation via QEMU to install it to a hard drive, which we can then, in turn, serve to our real sparcstation.  

This is done in two commands: 

