Conspire was a FreeBSD based jail on [[Atlas (Former VM
Server)]] that performed the duty of
CIF's Mumble server. It got lost when Atlas lost its RAID array in
2016-17, and due to lack of use prior to that, we decided not to bother
rebuilding it.

The information below is retained for reference only.

Setup
-----

Conspire is a vanilla FreeBSD install into a jail on Atlas. Follow
normal jail setup and configuration procedures, being sure to install
useful/necessary tools (vim, screen, etc).

Murmur
------

The actual program that handles the Mumble server is called Murmer. Head
over to ports, at the following directory:

```
cd /usr/ports/audio/murmur
```

From here, you can install the Murmur server with the following command:

```
make install clean
```

This will install the Murmur server to the jail. Next you must set the
configurations for the server. Open the following file:

```
vim /usr/local/etc/murmur.ini
```

And make the following adjustments:

```
host=###.###.220.56  
serverpassword=7#Q^9+_d9c75.9f
logdays=31
registerName=Conspire
port=64738
```

Note that port 64738 is the default port. You can make it whatever you
like, just be sure that ResNet has it enabled for use on the CIF
subdomain in the firewall.

Set the superuser password with:

```
murmurd -supw (superuser password for server)
```

Issues
------

Because the Murmur server is a relatively new development for CIF, the
following fields were left at default for murmur.ini:

-   users
-   bandwidth

The server should be monitored to better assess the level at which these
fields should be configured. With no prior data, how Atlas will react to
any given situation is sketchy guesswork at best.

