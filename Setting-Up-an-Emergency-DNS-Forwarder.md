First and foremost, if you've stumbled upon this page, something horribly wrong has occurred, or someone has not informed you of many of the quirks of the CIF network.  

Internal DNS queries should be handled by [[Distress]] and [[Malignity]], our IPA servers, whilst external DNS queries should be handled by [[Abbott]] and [[Costello]], our two external DNS servers.  DHCP to the 3rd floor of Anderson is considered an Internal service, so is served the Internal DNS servers (Of which, if the query is not contained within those servers, it will forward to 1.1.1.1 and 1.0.0.1).  

The only situations in which you will have to worry about anything on this page is if BOTH [[Distress]] & [[Malignity]] stop serving DNS records, in which case you have a gigantic problem on your hands, or if no one told you that DHCP to the third floor served the IP address of [[Distress]] & [[Malignity]], and you have moved those IP addresses, or replaced those servers.  

If [[Distress]] & [[Malignity]] die, it is likely due to a bug in a FreeIPA update (Which happened in April 2026).  We solved this by restoring a slightly old backup, and running the command to update ipa's certs (After it was found that the update crashed mid install, and destroyed a cert or 3).  


This guide is mostly from [[Statler]]'s setup page, as it was the last computer to which was used for this purpose.  

## DNS forwarder setup.  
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

We forward directly to 1.1.1.1 and 1.0.0.1, though we may want to look into forwarding to the upstream University of Rochester DNS servers, if the need arises to use such a system again.  (Which it should not, and you should make sure does not)
 