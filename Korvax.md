Korvax is a bit of a general-purpose server for us.  It was purchased in Spring 2026, when we were in rather desperate need of a new server, as many of ours were actively decaying (And it seemed unlikely to get any through the University).  

As of right now, it does the following: 
DHCP on 220 VLAN <br>
DHCP on Internal Network 1 <br>
DHCP on Internal Network 2 <br>
DHCP on Internal Network 3 <br>
DHCP on Internal Network 4 <br>
NAT for Internal Network 1 <br>
NAT for Internal Network 2 <br>
NAT for Internal Network 3 <br>
NAT for Internal Network 4 <br>
Server Monitor <br>
Auto Updater <br>
Fire tracker <br>
Todo <br>
Password Portal <br>
Other Misc Python Scripts. <br>



## Hardware
Component | Specs
--- | ---
CPU | 2x Intel(R) Xeon(R) E5-2658 @ 2.40GHz
Cores/Threads | 2X (8/16), for a total of 32 threads
RAM | 16 GB DDR3
Storage | 64GB SAS drive.  
IP | eth0: `###.###.220.2`
IP | eth1: `$$$.$$$.1.1`
IP | eth2: `$$$.$$$.2.1`
IP | eth4: `$$$.$$$.3.1`
GPU | Matrox MGA G200e
OS | Debian 13

# Setup

Let me just start the setup page by saying, I hate Systemd (more on this in a sec).  Korvax has a lot of network ports.  When it came to us, it had 4 SFP+ ports (Fiber), and 4 General RJ45 Gigabit ports.  Two of the SFP ports were removed, on account of CIF not having anything to connect fiber to (And not having any fiber to connect to).  

As of this moment, Korvax has 10 total network ports (2 SFP+, 4 RJ45, and 4 more RJ45 on an extention card).  Due to what we're doing with Korvax, this is pretty much perfect, since we have 4 internal networks.  Unfortunately, Systemd is a really stupid program, and, upon each startup, renames every network port to something rather random (Not even persistent upon rebooting).  This is, obviously, non-ideal.  So, before we do anything else, we need to "fix" this, which is surprisingly not difficult to do on Debian.  This is, to say, that this fix *helps* in that only a few things get moved around, instead of everything.  

To do this, edit /etc/default/grub
```sudo nano /etc/default/grub```
to add the following line: 
```GRUB_CMDLINE_LINUX="net.ifnames=0"```

Then, 
```sudo update-grub``
and, 
```sudo reboot -h now```

And now, the names should  in the eth[0-9] scheme!  Everything else on this page presumes that you've done this.  

## Setting IP addresses: 
Edit /etc/network/interfaces
```sudo nano /etc/network/interfaces```
Make sure it contains the following information: 

```source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

allow-hotplug eth0
iface eth0 inet static
    address ###.###.220.2
    netmask 255.255.255.0
    gateway ###.###.220.250
    dns-nameservers ###.###.220.29 ###.###.220.28

allow-hotplug eth1
iface eth1 inet static
    address $$$.$$$.1.1
    netmask 255.255.255.0

allow-hotplug eth2
iface eth2 inet static
    address $$$.$$$.2.1
    netmask 255.255.255.0

allow-hotplug eth4
iface eth4 inet static
    address $$$.$$$.3.1
    netmask 255.255.255.0
#    pre-up /usr/sbin/ethtool -s eth4 speed 10 duplex half autoneg off
```


Then, of course, restart networking. 
```sudo systemctl restart networking```

Make sure that all of the proper switches are connected to the proper ports of Korvax!  If you are unsure of things, please look at the Network Map!  

## DHCP
Korvax replaces [[Websharp]] for this purposes, though it uses a different program to do so.  This is due to isc-dhcp-server being eol'd by its makers.  Instead, they encourage the use of Kea.  Unfortunately for us, and our sanity, Kea is slightly more difficult to set up than isc-dhcp-server, though nothing we can't handle!  

First things first, make sure you have everything you need: 
```sudo apt-get install kea kea-dhcp4-server kea-admin```

Then, we get to edit some files to do what we want it to do.  
Namely, /etc/kea/kea-dhcp4.conf 
```sudo nano /etc/kea/kea-dhcp4.conf ```

```
{
    "Dhcp4": {
        "interfaces-config": {
            "interfaces": [ "eth0", "eth1", "eth2", "eth4" ]
//            "dhcp-socket-type": "raw"
        },
        "loggers": [
          {
            "name": "kea-dhcp4",
            "severity": "DEBUG",
            "debuglevel": 99,
            "output_options": [
              {
                "output": "stdout"
              }
            ]
          }
        ],
        "subnet4": [
            {
                "id": 1,
                "subnet": "###.###.220.0/24",
                "interface": "eth0",
                "pools": [ { "pool": "###.###.220.100 - ###.###.220.255" } ],
                "option-data": [
                    {
                        "name": "routers",
                        "data": "###.###.220.250"
                    },
                    { 
                        "name": "domain-name-servers",
                        "data": "###.###.220.29, ###.###.220.28"
                    }
                ]
            },
            {
                "id": 2,
                "subnet": "$$$.$$$.1.0/24",
                "interface": "eth1",
                "pools": [ { "pool": "$$$.$$$.1.2 - $$$.$$$.1.75" } ],
                "option-data": [
                    {
                        "name": "routers",
                        "data": "$$$.$$$.1.1"
                    },
                    {
                        "name": "domain-name-servers",
                        "data": "###.###.220.29, ###.###.220.28"
                    }
                ]
            },
            {
                "id": 3,
                "subnet": "$$$.$$$.2.0/24",
                "interface": "eth2",
                "pools": [ { "pool": "$$$.$$$.2.3 - $$$.$$$.2.100" } ],
                "option-data": [
                    {
                        "name": "routers",
                        "data": "$$$.$$$.2.1"
                    },
                    {
                        "name": "domain-name-servers",
                        "data": "###.###.220.29, ###.###.220.28"
                    }

                ]
            },
            {
                "id": 4,
                "subnet": "$$$.$$$.3.0/24",
                "interface": "eth4",
                "pools": [ { "pool": "$$$.$$$.3.2 - $$$.$$$.3.100" } ],
                "option-data": [
                    {
                        "name": "routers",
                        "data": "$$$.$$$.3.1"
                    },
                    {
                        "name": "domain-name-servers",
                        "data": "###.###.220.29, ###.###.220.28"
                    }
                ]
            }
        ]
    }
}
```

Then, of course, enable and start kea-dhcp4-server!
```sudo systemctl enable --now kea-dhcp4-server```

Make sure it's running, of course, and make sure that it is actually serving DHCP to the 220 vlan, as well as Internal Networks 1, 2, and 3.  

## Fire
Todo later (I swear I'll get to it)

## Todo
Most of this section is derived from https://otterwiki.com/Installation, specifically under the "From source as WSGI application with uwsgi" section.  

First things first, you need to install a few packages 
```
sudo apt install git build-essential python3-dev python3-venv
```

The standard I set was to put all the data for otterwiki inside of the home directory of a dedicated otterwiki user.  Since Korvax is set up have NFS directories in the /home directory, the standard for that user is /home_local/otterwiki.  

To add the new user, 
```
sudo useradd -m -d /home_local/otterwiki username
```

I'd recommend you continue from this point as the otterwiki user, to do this first elevate your session to root, then su to otterwiki, then of course change your directory to the new user's home
```
su - 
su otterwiki
cd /home_local/otterwiki
```

Next, you'll have to clone the otterwiki repository and change into the directory of that cloned repo.  

```
git clone https://github.com/redimp/otterwiki.git
cd otterwiki
```

You'll then need to create and initialize the place where our data lives.  

```
mkdir -p app-data/repository
git init -b main app-data/repository
``` 

Then, you'll need to add some stuff to a settings.cfg file. 
```
echo "REPOSITORY='${PWD}/app-data/repository'" >> settings.cfg
echo "SQLALCHEMY_DATABASE_URI='sqlite:///${PWD}/app-data/db.sqlite'" >> settings.cfg
echo "SECRET_KEY='$(python3 -c 'import secrets; print(secrets.token_hex())')'" >> settings.cfg
```

Next, we'll have to create a virtual environment in Python.  

```
python3 -m venv venv
./venv/bin/pip install -U pip uwsgi
./venv/bin/pip install .
```

Next, you'll be able to create a systemd service to start everything up for you! 

Put the following in ```/etc/systemd/system/otterwiki.service``` 
```
[Unit]
Description=uWSGI server for An Otter Wiki

[Service]
User=otterwiki
Group=otterwiki
Environment=OTTERWIKI_SETTINGS=/home_local/otterwiki/otterwiki/settings.cfg
ExecStart=/home_local/otterwiki/otterwiki/venv/bin/uwsgi --http 127.0.0.1:8080 --enable-threads --die-on-term -w otterwiki.server:app
SyslogIdentifier=otterwiki

[Install]
WantedBy=multi-user.target
```

Then, of course, reload systemd, enable and start it.  
```
systemctl daemon-reload
systemctl start otterwiki.service
systemctl enable otterwiki.service
```

Run ```systemctl status otterwiki.service``` and look for errors (Something somewhere probably caused some problem).  

Once here, open up ```http://IP_ADDRESS:8080``` in your web browser, and set up a new account (This account will have admin privileges).  From here, you can also configure other bits of the wiki to make it look nicer.  

Once everything is all set up, you need to set up a new reverse proxy rule with Apache.  
Put the following in ```/etc/apache2/sites-enabled/todo.conf```

```
<VirtualHost *:80>
    ServerName todo.cif.rochester.edu
    ProxyPreserveHost On
    ProxyPass / http://localhost:8080/
    ProxyPassReverse / http://localhost:8080/
</VirtualHost>
```

Then, of course, you'll need to populate todo with all of the proper things in which we need to still do!  In an ideal world, there will be a backup of .md files to which you can use to populate everything.  If not, otterwiki allows you edit files directly (And add them, as you would expect from a wiki).  

## Password Portal
Todo Later (Really, it'll get uploaded to a github project)

## Status
Todo later (I'm a trustworthy Fellow)

## Random Internal Websites
Todo later (You can trust that I will do it at some point).  

