## Information
* IP = `###.###.220.33`
* Purpose = Fail-over for DHCP, Mail, and DNS
* Kerberized logins = No
* AFS client = No
* OS = Debian 7
* Model = Intel NUC

It is a DHCP peer with [[wintermute]], has DNS mirrored from [[labmistress]], and acts as our mail server. It was deprecated and replaced with [[dantooine]] and [[taris]] for DNS, and [[ben]] for DHCP in January 2020.

## Roles DHCP
[[Wintermute]] and Neuromancer are the CIF network DHCP servers, configured for DHCP failover.
### Configuration
#### Sync Clocks
As DHCP is relatively time-sensitive clocks should be synced to avoid time skew causing problems.

Install ntp: <code>apt-get install ntp</code> and ntp should automagically work.
#### Configuring DHCP
##### Configuring on Primary
On the primary DHCP server add a failover stanza as follows to /etc/dhcp/dhcpd.conf

<pre>  failover peer "failover-peer" {
    primary;
    address 128.151.220.32;
    port 519;
    peer address 128.151.220.33;
    peer port 520;
    max-response-delay 60;
    max-unacked-updates 10;
    mclt 3600;
    split 128;
    load balance max seconds 3;
  }

</pre>and add the following line to the subnet pool:

<pre>  failover peer "failover-peer";

</pre>Then generate a key using the command <code>dnssec-keygen -a HMAC-MD5 -b 512 -r keyboard -n USER DHCP_OMAPI</code> and reading the resulting files. Then add the following stanza

<pre>  omapi-port 7911;
  omapi-key omapi_key;
  key omapi_key {
     algorithm hmac-md5;
     secret <insert secret here>;
  }
</pre>
##### Configuring on Failover
Install isc-dhcp-server through apt-get. Then copy over /etc/dhcpd.conf from the primary and replace the failover peer stanza with:

<pre>  failover peer "failover-peer" {
    secondary;
    address 128.151.220.33;
    port 520;
    peer address 128.151.220.32;
    peer port 519;
    max-response-delay 60;
    max-unacked-updates 10;
    load balance max seconds 3;
  }

</pre>Restart both DHCP servers.
## DNS
Neuromancer is set up as a slave DNS replicating from [[labmistress]].
### Configuration
Configure the same as [[wintermute]].

## Mail Server
Not much is known about the exact setup, but it is assumed to be very similar to [[Data]], its precursor that was a VM on Sunstorm.