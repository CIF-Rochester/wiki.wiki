Statler was a server that was set up for an Intro to Linux Tech Seminar in 2026S.  It is an extremely basic setup, effectively only having a bare-standard Debian Install, and a few other small things here and there.  Statler is not kerberized, instead having a few default users "user0, user1, user2, user3, user4, user5, user6, user7, user8, & user9", each with a default password.  Each account has some basic things to do, for the interactive portion of the Linux Tech Seminar.  Statler remains around on the off chance that we wish to do another tech seminar using the same materials.  

In April early 2026, an update to [[Distress]] and [[Malignity]] took down the DNS servers for our internal devices (including those devices connected on the third floor of Anderson).  To combat this, Statler was temporarily used as a DNS forwarder, and was placed at ```###.###.220.29```, whilst [[Distress]] and [[Malignity]] were being repaired.  Statler is still set up to do this, if need be.  


## Hardware
Component | Specs
--- | ---
System | Mac Mini 3,1
CPU | Intel Core 2 Duo P8400 @ 2.26 GHz
Cores/Threads | 2/2
RAM | 2x2GiB DDR3 (4 GB total)
Storage | 300gb HDD
IPs | ```###.###.220.40```
GPU | Nvidia GeForce 9400
OS | Debian 13.  

## Install
There is very little special about how Statler was Set up, in all honesty.  It has a bog-standard Debian Install, albeit with a static IP.  Each of the temporary users has a home directory with a number of files, to test various linux commands with.  

##DNS forwarder setup.  
This is honestly pretty simple, and can be done on any computer, so long as it is running Debian 13.  

First, you have to install BIND, which is the DNS service for Debian.  
```sudo apt install bind9```

Second, you have to edit the /etc/bin/named.conf.options file, to allow for forwarding.  
```sudo nano /etc/bind/named.conf.options```

```
options {
        directory "/var/cache/bind";
        forwarders {
                1.1.1.1;
                1.0.0.1;
        };
};
```

We forward directly to 1.1.1.1 and 1.0.0.1, though we may want to look into forwarding to the upstream University of Rochester DNS servers, if the need arises to use such a system again.  
 