This page is also known as "How to DNS", for it tells you how to install an external DNS server for the University of Rochester Computer Interest Floor's Network.  Presently, our external DNS servers are called [[abbott]] and [[costello]], though they were previously known as [[eora]], [[talos]], [[dantooine]], [[taris]], [[labmistress]], [[labmaster]], [[neuromancer]], and [[wintermute]].  Of note here is [[neuromancer]] and [[wintermute]], which are the names University IT believes to be [[abbott]] and [[costello]].  This is a recurring issue, and has been the case for a very long time.  

Our external DNS servers are located at `###.###.167.66` and `###.###.167.67`.  Due to the way our network works, these IP addresses cannot be changed, without much pestering to University IT, which very much is not even worth attempting.    

Our Primary External DNS server ([[abbott]]) pulls it's DNS information from our present Primary IPA server (At the time of this writing, this is [[citadel]]).  IPA only allows for one secondary/slave DNS server, to pass it's information to, so our secondary external DNS server ([[costello]]) pulls its information directly from [[abbott]], thereby creating a chain.  This is unideal, mainly for the fact that if [[abbott]] dies, the external DNS servers do not auto update.  

Under the condition that [[abbott]] Dies and you are unable to issue a replacement in the immediate future (Which is very much the recommended path), you can configure [[costello]] to pull it's information from Citadel by very much the same way Abbot does, which is written below in this document.  


Now that we've gotten that all out of the way, there are some presumptions that are made regarding this piece of documentation; 
1) You have already installed Debian onto a computer, and have set it up according to the "How to set up a server" page on this Wiki, including setting up it's static IP properly.   
2) Our Primary IPA Master (And, thereby DNS Master) is located at `###.###.220.31`
3) Our Primary external DNS server is located at (or will be located at) `###.###.167.66`
4) Our Secondary External DNS server is located at (Or will be located at) `###.###.167.67`


So, 
## How to DNS, a quick Guide.  

### On the Primary IPA server ([[citadel]]). 
Run the following commands to allow forwarding of our DNS zones to our primary external DNS server, thereby allowing it to become a slave.  
```
$ ipa dnszone-mod cif.rochester.edu.   --allow-transfer=###.###.167.66
$ ipa dnszone-mod 220.###.###.in-addr.arpa.   --allow-transfer=###.###.167.66
$ ipa dnszone-mod 167.###.###.in-addr.arpa.   --allow-transfer=###.###.167.66
```

### On the Primary External DNS server ([[abbott]]). 

Install the required packages
```
# apt-get install bind9 bind9-dnsutils
```

Configure it to pull the correct stuff from the primary IPA server.
```
# nano /etc/bind/named.conf.local
```
Copy the following thing into '/etc/bind/named.conf.local'

```
zone "cif.rochester.edu" {
    type slave;
    masters { ###.###.220.31; };
    allow-transfer { ###.###.167.67; };
    file "/var/cache/bind/cif.rochester.edu.zone";
};

zone "220.###.###.in-addr.arpa" {
    type slave;
    masters { ###.###.220.31; };
    file "/var/cache/bind/220.###.###.rev";
    allow-transfer { ###.###.167.67; };
};

zone "167.###.###.in-addr.arpa" {
    type slave;
    masters { ###.###.220.31; };
    file "/var/cache/bind/167.###.###.rev";
    allow-transfer { ###.###.167.67; };
};
```
Change ownership of the /var/cache/bind folder to the default BIND user.  
```
# chown bind:bind /var/cache/bind
```

Restart named, and you should be all set!  
```
# systemctl restart named
```

Just to check, you can run the following command, where NAME is the name of your favorite CIF server.  
```
dig NAME.cif.rochester.edu @###.###.167.66
```

### For the secondary External DNS ([[costello]]).  

Install the required packages
```
# apt-get install bind9 bind9-dnsutils
```

Configure it to pull the correct stuff from the primary external DNS server.
```
# nano /etc/bind/named.conf.local
```
Copy the following thing into '/etc/bind/named.conf.local'

```
zone "cif.rochester.edu" {
    type slave;
    masters { ###.###.167.66; };
    file "/var/cache/bind/cif.rochester.edu.zone";
};

zone "220.###.###.in-addr.arpa" {
    type slave;
    masters { ###.###.167.66; };
    file "/var/cache/bind/220.###.###.rev";
};

zone "167.###.###.in-addr.arpa" {
    type slave;
    masters { ###.###.167.66; };
    file "/var/cache/bind/167.###.###.rev";
};
```

Change ownership of the /var/cache/bind folder to the default BIND user.  
```
# chown bind:bind /var/cache/bind
```

Restart named, and you should be all set!  
```
# systemctl restart named
```

Just to check, you can run the following command, where NAME is the name of your favorite CIF server.  
```
dig NAME.cif.rochester.edu @###.###.167.66
```

And, if all went well, everything should be all set to go, and you should have 2 external DNS servers, acting as slaves of our Hidden Master DNS server.  
