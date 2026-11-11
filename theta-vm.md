Theta is our internal Web server, forwarding traffic to any VMs/Containers intended to be viewed by members of the University of Rochester Community (Anything on Subnet 8 and 4), as well as serving http://start.cif.rochester.edu & http://shenaniganry.cif.rochester.edu/.  

It was named theta in accordance to our apparent naming convention regarding web servers, in which they are named after greek letters, for some reason.  

It is a Virtual Machine, run by [[Hosnian]]

## Hardware
Component | Specs
--- | ---
Model |  KVM/QEMU Standard PC
CPU | QEMU Virtual version (2) @ 2.80 GHz
Cores/Threads | 2 Cores, 2 Threads
RAM | 4 GB DDR3
Storage | 256GB SATA drive.  
IP | eno1: `###.###.220.10`
OS | Debian 13

## Installation

First and foremost, make a new VM on Hosnian, installing Debian to it.  A guide on how to do this *should* be present on that aforementioned page.  Make sure to set a static IP in Debian!  

Once you have the VM made and debian installed, you will need to add two more network devices, in the Proxmox WebUI.  To do this, shut the VM down, then go into "hardware", then "add", "Network Device".  Select `vmbr3` and `vmbr5`, so that Theta can reach those two subnets.  

Then, once you restart Theta, edit `/etc/network/interfaces`
```
allow-hotplug ens18
iface ens18 inet static
        address ###.###.220.10/24
        gateway ###.###.220.250
        # dns-* options are implemented by the resolvconf package, if installed
        dns-nameservers ###.###.220.29 ###.###.220.28
        dns-search cif.rochester.edu

allow-hotplug ens19
iface ens19 inet static
        address $$$.$$$.4.8

allow-hotplug ens20
iface ens20 inet static
        address $$$.$$$.8.8
```
Then, restart networking.  You don't have sudo yet, so make sure to su first!  
```
systemctl restart networking.  
```

Then, install a few packages you may need
```
apt-get install apache2 sudo freeipa-client
```

I'd recommend you kerberize the machine, to make it easier on everyone.  Don't set up automount.  
```
ipa-client-install --mkhomedir.  
```

Now that that's all done, it's time to add all of the apache conf files that we may need.  Presently, there should be conf files for prime, start, shenaniganry, and soap.  

```
sudo nano /etc/apache2/sites-enabled/prime.conf
```
```
<VirtualHost *:80>
    ServerName prime.cif.rochester.edu
    ProxyPreserveHost On
    ProxyPass / http://$$$.$$$.4.101/
    ProxyPassReverse / http://$$$.$$$.4.101/
    RequestHeader set X-Forwarded-Proto "https"
    RequestHeader set X-Forwarded-Port "443"
    ProxyAddHeaders On
</VirtualHost>

```
```
sudo nano /etc/apache2/sites-enabled/shenaniganry.conf 
```
```
<VirtualHost *:80>
    DocumentRoot "/var/www/posts"
    ServerName shenaniganry.cif.rochester.edu
</VirtualHost>
```
```
sudo nano /etc/apache2/sites-enabled/start.conf 
```
```
<VirtualHost *:80>
    DocumentRoot "/var/www/start"
    ServerName start.cif.rochester.edu
</VirtualHost>
```
```
sudo nano /etc/apache2/sites-enabled/soap.conf  
```
```
<VirtualHost *:80>
    ServerName soap.cif.rochester.edu
    ProxyPreserveHost On
    ProxyPass / http://$$$.$$$.8.102:5000/
    ProxyPassReverse / http://$$$.$$$.8.102:5000/
</Virtualhost>
```

of course, put the correct index.html files (And generators, in the case of shenaniganry) in the corresponding directories.  
I believe all of these have Github repos for you to pull from if you *need*, but I would heavily recommend pulling from the previous server hosting both start and shenaniganry, so no information is lost.  

Then, you'll have to enable a few apache modules
```
sudo a2enmod proxy proxy_http headers
```

Then, you should be able to restart apache without problem!  
```
sudo systemctl restart apache2
```

Then, you should be all se to go, if that last bit didn't crash.  If it didn't look through the journalctl for apache, and see what went wrong.  9 times out of 10, either a module was forgotten, or something was mistyped.  

## On [[Distress]]
Make sure to create A records for everything that is hosted here (Or proxied from here), and have them point to Theta's IP address!  If you are on UR_Connected, there is a DNS Cache that may keep a record for longer than it should, if you are moving it from one IP to another.  Lab machines do not have this quirk.  

You can make sure things are going in the correct place via DNS with the `dig` command.  `dig example.com`, for example. 

## Final notes
I'd recommend visiting every one of the websites, to make sure they function.  If they function on a lab machine, but not on a laptop, it is probably that DNS Caching I mentioned earlier.  If you're moving something from one server to another, keep the old service running for an additional day (Or have it forward from there to the new location with a 301, or via proxypass).  