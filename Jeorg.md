Jeorg was set up to be a mirror of [[Korvax]].  It was donated to CIF in S2026.  It is a Dell Poweredge R430.  

As of right now, it does the following: 
DHCP on 220 VLAN 
DHCP on Internal Network 1 
DHCP on Internal Network 2 
DHCP on Internal Network 3 
DHCP on Internal Network 4 
NAT for Internal Network 1 
NAT for Internal Network 2 
NAT for Internal Network 3 
NAT for Internal Network 4 

## Hardware
Component | Specs
--- | ---
CPU | 2 x Intel(R) Xeon(R) E5-2660 v4 (56) @ 3.20 GHz
Cores/Threads | 2X (14/28), for a total of 56 threads
RAM | 64 GB DDR3
Storage | 500GB SATA drive.  
IP | eno1: `###.###.220.5`
IP | eno2: `$$$.$$$.1.5`
IP | eno3: `$$$.$$$.2.5`
IP | eno4: `$$$.$$$.3.5`
IP | enp5s0f3: `$$$.$$$.4.5`
GPU | Matrox MGA G200eR2
OS | Debian 13

## Setting IP addresses: 

Edit ```/etc/network/interfaces``` to be the following.  

```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
allow-hotplug eno1
iface eno1 inet static
        address ###.###.220.5/24
        gateway ###.###.220.250
        dns-nameservers ###.###.220.29 ###.##.220.28
        dns-search cif.rochester.edu

allow-hotplug eno2
iface eno2 inet static
        address $$$.$$$.1.5/24
        netmask 255.255.255.0
        dns-nameservers ###.###.220.29 ###.###.220.28
        dns-search cif.rochester.edu

allow-hotplug eno3
iface eno3 inet static
        address $$$.$$$.2.5/24
        netmask 255.255.255.0
        dns-nameservers ###.###.220.29 ###.###.220.28
        dns-search cif.rochester.edu

allow-hotplug eno4
iface eno4 inet static
        address $$$.$$$.3.5/24
        netmask 255.255.255.0
        dns-nameservers ###.###.220.29 ###.###.220.28
        dns-search cif.rochester.edu

allow-hotplug enp5s0f3
iface enp5s0f3 inet static
        address $$$.$$$.4.5/24
        netmask 255.255.255.0
        dns-nameservers ###.###.220.29 ###.###.220.28
        dns-search cif.rochester.edu

allow-hotplug enp5s0f0
iface enp5s0f0 inet static
        address $$$.$$$.6.5/24
        netmask 255.255.255.0
        dns-nameservers ###.###.220.29 ###.###.220.28
        dns-search cif.rochester.edu

```


Then, of course, restart networking. 
```sudo systemctl restart networking```

Make sure that all of the proper switches are connected to the proper ports of Jeorg!  If you are unsure of things, please look at the Network Map!  

## DHCP
Jeorg is set up to be a complete backup of [[Korvax]], in a way for high availability.  That is, to say, that it will take over most of the jobs of [[Korvax]] on the contingency that it fails (Presently, the jobs it takes over include DHCP and Routing for all of our internal networks).  

```
{
    "Dhcp4": {
        "interfaces-config": {
            "interfaces": [ "eno1", "eno2", "eno3", "eno4", "enp5s0f3" ]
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
        "hooks-libraries": [{
            "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so",
            "parameters": { }
        }, {
            "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_ha.so",
            "parameters": {
                "high-availability": [{
                    "this-server-name": "jeorg",
                    "mode": "hot-standby",
                    "heartbeat-delay": 10000,
                    "max-response-delay": 10000,
#                    "max-ack-delay": 5000,
                    "max-unacked-clients": 1,
                    "max-rejected-lease-updates": 1,
                    "peers": [{
                        "name": "korvax",
                        "url": "http://$$$.$$$.6.6:8005/",
                        "role": "primary",
                        "auto-failover": true
                    }, {
                        "name": "jeorg",
                        "url": "http://$$$.$$$.6.5:8005/",
                        "role": "standby",
                        "auto-failover": true
                    }]
                }]
            }
        }],
        "subnet4": [
            {
                "id": 1,
                "subnet": "###.###.220.0/24",
                "interface": "eno1",
                "pools": [ { "pool": "###.###.220.100 - ###.###.220.245" } ],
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
                "interface": "eno2",
                "pools": [ { "pool": $$$.$$$.1.11 - $$$.$$$.1.75" } ],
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
                "interface": "eno3",
                "pools": [ { "pool": "$$$.$$$.2.11 - $$$.$$$.2.100" } ],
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
                "interface": "eno4",
                "pools": [ { "pool": "$$$.$$$.3.11 - $$$.$$$.3.100" } ],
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
            },
            { 
                "id": 5,
                "subnet": "$$$.$$$.4.0/24",
                "interface": "enp5s0f3",
                "pools": [ { "pool": "###.###.4.11 - ###.###.4.100" } ],
                "option-data": [
                    {
                        "name": "routers",
                        "data": "$$$.$$$.4.1"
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

Make sure it's running, of course, and make sure that it is actually serving DHCP to the 220 vlan, as well as Internal Networks 1, 2, 3, & 4.  

## Routing

You will need to install some stuff to make routing work, most notably the iptables-persistent package.  Install it in the normal way, then edit the following file: 

```
sudo nano /etc/iptables/rules.v4
```

```
*filter
:INPUT ACCEPT [3296:365047]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [3433:347213]
-A INPUT -p vrrp -j ACCEPT
-A FORWARD -i eno2 -o eno1 -j ACCEPT
-A FORWARD -i eno3 -o eno1 -j ACCEPT
-A FORWARD -i eno4 -o eno1 -j ACCEPT
-A FORWARD -i enp5s0f3 -o eno1 -j ACCEPT
-A FORWARD -i eno1 -o eno2 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -i eno1 -o eno3 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -i eno1 -o eno4 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -i eno1 -o enp5s0f3 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
COMMIT
*nat
:PREROUTING ACCEPT [514:41548]
:INPUT ACCEPT [82:9284]
:OUTPUT ACCEPT [44:2702]
:POSTROUTING ACCEPT [7:444]
-A POSTROUTING -o eno1 -j MASQUERADE
-A POSTROUTING -o eno2 -j MASQUERADE
COMMIT
```

## High Availability Routing

We want [[Korvax]] as the primary service for Routing, whilst allowing Jeorg to take over these responsibilities if Korvax, for whatever reason, goes down.  We do this with a little tool called keepalived, which should be installed in the usual manner with apt.  

The way this works is connects our real IP to a virtual one on the desired computer, and changes which real IP it connects to based on what computer is available.  

```
vrrp_instance VI_1 {
    state BACKUP
    interface eno2
    virtual_router_id 51
    priority 99
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass 1111
    }
    virtual_ipaddress {
        $$$.$$$.1.1
    }
    # Allow packets addressed to the VIPs above to be received
    accept
}       

vrrp_instance VI_2 {
    state BACKUP
    interface eno3
    virtual_router_id 51
    priority 99
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass 1111
    }
    virtual_ipaddress {
        $$$.$$$.2.1
    }
    # Allow packets addressed to the VIPs above to be received
    accept
}

vrrp_instance VI_3 {
    state BACKUP
    interface eno4
    virtual_router_id 51
    priority 99
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass 1111
    }
    virtual_ipaddress {
        $$$.$$$.3.1
    }
    # Allow packets addressed to the VIPs above to be received
    accept
}

vrrp_instance VI_4 {
    state BACKUP
    interface enp5s0f3
    virtual_router_id 51
    priority 99
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass 1111
    }
    virtual_ipaddress {
        $$$.$$$.4.1
    }
    # Allow packets addressed to the VIPs above to be received
    accept

}
```

## OpenVAS

OpenVAS is a security suite that allows us to cleanly scan all of the things on CIF's Network(s) for security vulnerabilities.  It is quite a nice piece of software, and is set up to E-Mail the Tech Directors on a regular basis with vulnerabilities.  

It was installed using a script, which should easily be able to be found by searching up a way to install OpenVAS on Debian-based systems.  

