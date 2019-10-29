Wintermute is a VM on [[Sunstorm]] running Debian 7
(Wheezy).

Roles
-----

### DHCP

Wintermute uses the `isc-dhcp-server` daemon, to serve as out primary
dhcp server.

#### Configuration

The `isc-dhcp-server` daemon was installed via apt-get and
`/etc/dhcp/dhcpd.conf` was edited to configure it. The following subnet
section was added so that it and [[neuromancer]]
would serve IP's for the upper half our subnet.

```
subnet 128.151.220.0 netmask 255.255.255.0 {
    option subnet-mask 225.225.225.0;
    option routers 128.151.220.250;
    pool {
        failover peer "failover-peer";
        range 128.151.220.128 128.151.220.249;
    }
}
```

Additionaly the lines:

```
option domain-name "cif.rochester.edu";
option domain-name-servers 128.151.220.32,128.151.220.33;
```

were added.

### DNS

Wintermute is set up to serve as a secondary DNS server replicating from
[[labmistress]]

#### Configuration

Install `bind9` and `bind9-utils`: `apt-get install bind9 bind9-utils`

create a file `/etc/bind/named.conf.cif-zones` with the following
content:

```
zone "cif.rochester.edu" IN {
    type slave;
    file "/var/cache/bind/cif.rochester.edu.zone";
    // allow-update { none; };
    //allow-transfer { 129.151.220.31/32; };
    masters { 128.151.220.31; };
};
zone "lists.cif.rochester.edu" IN {
    type slave;
    file "/var/cache/bind/lists.cif.rochester.edu.zone";
    // allow-update { none; };
    //allow-transfer { 129.151.220.31/32; };
    masters { 128.151.220.31; };
};
zone "220.151.128.in-addr.arpa" IN {
    type slave;
    file "/var/cache/bind/220.151.128.rev";
    // allow-update { none; };
    //allow-transfer { 192.168.0.1/32; };
    masters { 128.151.220.31; };
};
```

Then open `/etc/bind/named.conf.default-zones` and add the lines:

```
view "default" in {
    match-clients {"any"; }; // all other hosts
    recursion no;
```

to the front and the line:

```
};
```

to then end enclosing all zones in a single view.

Then open `/etc/bind/named.conf.local` and add the lines:

```
view "local" in {
    match-clients {128.151.220.0/24; };
    recursion yes;
    additional-from-auth yes;
    additional-from-cache yes;
    include "/etc/bind/named.conf.cif-zones";
};
view "external" in {
    match-clients {"any"; }; // all other hosts
    recursion no;
    include "/etc/bind/named.conf.cif-zones";
};
```

creating separate views for CIF's network and everybody else,
explicitly allowing CIF IPs to do recursive lookups.

Then add the following lines to the option stanza of
`/etc/bind/named.conf.options`:

```
recursion no;
additional-from-auth no;
additional-from-cache no;
```

to disable recursion for all views where it is not explicitly enabled.

### Certificate Authority

Wintermute is our Certificate Authority used for issuing self signed
certs.

#### Configuration

First we need `openssl` so `apt-get install openssl` Then we need to
configure openssl to issue certs signed with our Root CA Cert.

(configuration was copied from [[Infra3]] we should
look into what is actually going on)

#### Use

##### Cert Requests

Certs can be requested with the command:

```
openssl req -new -nodes -out <server>-req.pem -keyout <server>-key.pem
```

This will output a cert req to the req.pem file and the servers private
key to the key.pem. These requests can then be approved and certificates
signed.

##### Signing Certs

A cert request can be approved with the command (where CA Name is
CA_server for a server cert, and CA_user for a user cert):

```
openssl ca -name <CA Name> -out <server>-cert.cer -infiles <server>-req.pem
```

which creates a cert based off of the request in the req.pem file.

##### Exporting to windows server

The easiest way to get these certs into Windows server seems to be to
have them in the pkcs12 format. They can be bundeled into this format
with the command:

```
openssl pkcs12 -export -out <server>.pfx -inkey <server>-key.pem -in <server>-cert.cer
```

This file can then be transferred to the windows server and easily
imported.

