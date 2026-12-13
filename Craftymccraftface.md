Craftymccraftface is the public-facing endpoint for CIF's Minecraft server system, a service offered to student organizations at the University of Rochester.  This server manages the pufferpanel instance, in addition to routing a series of nodes via NAT (which can, in turn be accessed by way of mc-router)

It has a good name.  Don't make fun of Craftymccraftface.  

## Hardware
Component | Specs
--- | ---
System | Dell OptiPlex 7050
CPU | Intel(R) Core(R) I7-6700 @ 4 GHz GHz
Cores/Threads | (4/8)
RAM | 16 GB DDR4
Storage | 250GB SATA SSD drive.  
IP | enp0s31f6: ###.###.167.76
IP | enp1s0f0: $$$.$$$.251.1
OS | Debian 13

## Install

Many things are going on with Craftymccraftface, as a series of different utilities and services are all interacting with each other to make the entire system.  As a result of this, subsections for how to set up each utility/service will be created.  

First and foremost, though, some fun little networking tidbits.  <br>
Port 25565 is only open on ###.###.167.69.  As a result of this, things need to be proxied from there to here with HAProxy.  <br>
Port 80 and Port 443 are only open on ###.###.167.68 and ###.###.167.69, so web traffic needs to be forwarded with Apache.  <br>

These are, in themselves, fairly trivial.  

### IPtables & NAT
Craftymccraftface is the router for the internal 251 network.  This is the network for all of the minecraft server nodes that pufferpanel utilizes.  By convention, IPs for these servers start at 101.  

To start with this, you will need to install `iptables`, `iptables-persistent`, and resolvconf
```
sudo apt install iptables iptables-persistent resolvconf
```
#### Networking and Static IP addresses.  

Once this is done, it's a good idea to set up our networking file, to set IPs as static. I would recommend running `ip addr`, to figure out the network names of each of your network interfaces (Systemd probably renamed them to something stupid).  Make sure to write that down.  On Craftymccraftface, these are presently `enp0s31f6` for the WAN and `enp1s0f0` for the LAN.  

To edit the networking file, edit `/etc/network/interfaces`
```
sudo nano /etc/network/interfaces
```

Then, modify it to look something like the following: 
```
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

allow-hotplug enp0s31f6
iface enp0s31f6 inet static
        address ###.###.167.76/27
        gateway ###.###.###.65
        # dns-* options are implemented by the resolvconf package, if installed
        dns-nameservers ###.###.167.66 ###.###.167.67 1.1.1.1
        dns-search cif.rochester.edu

allow-hotplug enp1s0f0
iface enp1s0f0 inet static
        address $$$.$$$.251.1
```

Then, of course, restart networking
```
sudo systemctl restart networking
```

#### sysctl nonsense.  

You have to enable the ability to forward ipv4 traffic.  This is done with sysctl on Debian.  

edit `/etc/sysctl.conf`, to change the kernel parameter.  
```
sudo nano /etc/sysctl.conf
``` 

To add the following
```
net.ipv4.ip_forward=1
```

Then, run the following command to reload that file
```
sudo sysctl -p
```

For some reason, this does not enable properly on reboot.  I don't know why.  Debian's documentation seems to imply that it should just work, but alas.  So, as a consequence, we have to do some schenaniganry with systemd. 

Create a new systemd service file: 
```
sudo nano /etc/systemd/system/sysctl_is_stupid.service 
```

Then, add the following to it.  
```
[Unit]
Description=sysctl
After=network.target

[Service]
ExecStart=/usr/sbin/sysctl -p
Type=simple
Restart=on-failure

[Install]
WantedBy=multi-user.target

```

Of course, you will have to reload the systemd daemons.  
```
sudo systemctl daemon-reload
```

Then, enable the new service
```
sudo systemctl enable sysctl_is_stupid.service 
```

You can optionally start the service, if you so desire.  

#### iptables...

And now, onto the fun part!  Actually configuring the iptables to do what we want them to do!  The rules on Craftymccraftface are more restrictive than they need to be, and contain much more than they strictly need to.  The default policy here is to deny most things, for the sake of security.  If you choose to run another game via this system, you will have to add an accept rule for a new port, in all likelihood.  

So, iptables.  They don't save information by default, hence the need for iptables-persistent.  These are stored in `/etc/iptables/rules.v4`
```
sudo nano /etc/iptables/rules.v4
```

Then, add the following: 
```
*filter
:INPUT DROP [476:28560]
:FORWARD DROP [0:0]
:OUTPUT ACCEPT [30604:3884635]
-A INPUT -i lo -j ACCEPT
-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A INPUT -s ###.###.167.69/27 -i enp0s31f6 -p tcp -m tcp --dport 80 -j ACCEPT
-A INPUT -s ###.###.167.69/27 -i enp0s31f6 -p tcp -m tcp --dport 25565 -j ACCEPT
-A INPUT -i enp1s0f0 -j ACCEPT
-A INPUT -i enp0s31f6 -p icmp -m icmp --icmp-type 8 -j ACCEPT
-A INPUT -i enp0s31f6 -p tcp -m tcp --dport 22 -j ACCEPT
-A FORWARD -i enp1s0f0 -o enp0s31f6 -j ACCEPT
-A FORWARD -i enp0s31f6 -o enp1s0f0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
COMMIT
*nat
:PREROUTING ACCEPT [1854:120478]
:INPUT ACCEPT [1:84]
:OUTPUT ACCEPT [4:282]
:POSTROUTING ACCEPT [1:60]
-A POSTROUTING -o enp0s31f6 -j MASQUERADE
COMMIT
```

## Apache

You will need to install apache to forward over pufferpanel
```
sudo apt-get install apache2
```

From here, you will need to create a new vhost file
```
sudo nano /etc/apache2/sites-enabled/pufferpanel.conf 
```

Then, add the following: 
```
    <VirtualHost *:80>
        ServerName mc.uofr.club

        ProxyPreserveHost On
        ProxyPass / http://localhost:8080/
        ProxyPassReverse / http://localhost:8080/

    RewriteEngine on
    RewriteCond %{HTTP:Upgrade} websocket [NC]
    RewriteCond %{HTTP:Connection} upgrade [NC]
    RewriteRule .* ws://localhost:8080%{REQUEST_URI} [P]
    </VirtualHost>

```

You will, of course, have to enable a few apache modules: 
```
sudo a2enmod proxy proxy_http proxy_wstunnel rewrite
```

Then, restart apache
```
sudo systemctl restart apache2
```

### Pufferpanel Setup.  

I did not set this one up, so the person who did should fill this part out...

### mc-router setup

I Did not set this one up, so the person who did should fill this part out...

# ON [[eta-vm]]
## Setup on other servers that has to be done.  

As mentioned before, traffic has to come in from ###.###.167.69, which is presently [[eta-vm]].  25565 traffic is handled by HAProxy, whilst 443 traffic is terminated into 80 traffic courtesy of apache.  

Setting up haproxy is fairly simple, but first you have to install it. 
```
sudo apt-get install haproxy
```

Then, you'll need to edit the configuration for HAproxy:
```
sudo nano/etc/haproxy/haproxy.cfg
```

Editing it to look like this: 
```
global
    log /dev/log local0
    log /dev/log local1 notice
    daemon

defaults
    log     global
    mode    tcp
    option  tcplog
    timeout connect 5s
    timeout client  1m
    timeout server  1m

frontend minecraft_front
    bind *:25565
    mode tcp
    default_backend minecraft_back

backend minecraft_back
    mode tcp
    server mc1 ###.###.167.76:25565 check
```

From there, you'll just have to configure the vhost file for the pufferpanel ui. 
```
sudo nano /etc/apache2/sites-enabled/pufferpanel.conf 
```

Adding this: 
```
<VirtualHost *:80>
    ServerName mc.uofr.club
    ProxyPreserveHost On
    ProxyPass / http://###.###.167.76:80/
    ProxyPassReverse / http://###.###.167.76:80/

    RewriteEngine on
    RewriteCond %{HTTP:Upgrade} websocket [NC]
    RewriteCond %{HTTP:Connection} upgrade [NC]
    RewriteRule .* ws://###.###.167.76:80%{REQUEST_URI} [P]
</VirtualHost>

```

Of course, make sure the proper modules are enabled.  All of these should be, except for proxy_wstunnel
```
sudo a2enmod proxy proxy_http proxy_wstunnel rewrite
```

Then, of course, (Unless the above modules were already loaded)
```
sudo systemctl restart apache2
```

If those modules were already loaded, you probably should just run: 
```
sudo systemctl reload apache2
```

Make sure to add everything to DNS!

## Final remarks: 

That should be all of the setup in relation to Craftymccraftface itself.  Of course, the nodes each have to be set up individually, with mc-router having each minecraft server name in the config file.  The actual minecraft server setup should be done in pufferpanel itself.  