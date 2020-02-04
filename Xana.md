Xana was a server acting as a router, providing NAT and DHCP for the [[Lab]] network. Xana was also responsible for printing on the Lab network, hosting the CUPS server for the lab machines.

Xana has been replaced by [[Frank]] and [[Guardian]], with [[Labmistress]] performing printer sharing.

## Setup

### DHCP for Lab
First, we install the required tools:

<pre>  apt-get install isc-dhcp-server

</pre>Note that the service will fail to start initially. This is because we need to setup the config files in /etc/dhcp/dhcpd.conf:


<pre>  option domain-name "cif.rochester.edu";
  option domain-name-servers ###.###.220.31, ###.###.220.30;

  subnet 192.168.1.0 netmask 255.255.255.0 {
      authoritative;
      range 192.168.1.128 192.168.1.250;
      option routers 192.168.1.1;
  }

</pre>Finally, we need to configure the interface that we want to broadcast from. In our case, we want to make this eth0 (our Lab VLAN). To do this, we need to edit the /etc/default/isc-dhcp-server file as so:


<pre>  #Defaults for dhcp initscript
  #sourced by /etc/init.d/dhcp
  #installed at /etc/default/isc-dhcp-server by the maintainer scripts
  #
  #This is a POSIX shell fragment
  #
  #On what interfaces should the DHCP server (dhcpd) serve DHCP requests"
  #Separate multiple interfaces with spaces, e.g. “eth0 eth1".
  INTERFACES="eth0" 

</pre>Then you may restart the service to bring it up successfully.


### IP Forwarding
Now we need to setup the machine to forward the lab VLAN to the internet. We can do this by adding rules to the iptables. Put the following in <code>/etc/network/if-up.d/00-firewall</code>:

<pre> #!/bin/sh
 
 PATH=/usr/sbin:/sbin:/bin:/usr/bin
 
 #
 #delete all existing rules.
 #
 iptables -F
 iptables -t nat -F
 iptables -t mangle -F
 iptables -X
 
 #Always accept loopback traffic
 iptables -A INPUT -i lo -j ACCEPT
 
 
 #Allow established connections, and those not coming from the outside
 iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
 iptables -A INPUT -m state --state NEW -i !eth1 -j ACCEPT
 iptables -A FORWARD -i eth1 -o eth0 -m state --state ESTABLISHED,RELATED -j ACCEPT
 
 #Allow outgoing connections from the LAN side.
 iptables -A FORWARD -i eth0 -o eth1 -j ACCEPT
 
 #Masquerade.
 iptables -t nat -A POSTROUTING -o eth1 -j MASQUERADE
 
 #Don't forward from the outside to the inside.
 #but allow servers to talk (--Isaac)
 iptables -A FORWARD -i eth1 -o eth0 ! -s ###.###.220.0/25 -j REJECT
 #iptables -A FORWARD -i eth1 -o eth1 -j REJECT
 
 #And, we want to redirect SMB traffic destined for web to labmistress so that GPs might work:
 iptables -t nat -A PREROUTING -i eth0 -p tcp -d ###.###.220.120 --dport 445 -j DNAT --to ###.###.220.31
 iptables -t nat -A PREROUTING -i eth0 -p tcp -d ###.###.220.2 --dport 445 -j DNAT --to ###.###.220.31
 
 #Enable routing.
 echo 1 > /proc/sys/net/ipv4/ip_forward

</pre>Next make this file executable. It should now be run whenever an interface is brought up. To apply changes immediately run it manually. 


This should be sufficient to forward the internet to the lab machines. The actual partitioning of the network happens in the browser interface of the lower switch (whiteout).

### CUPS and Printing
Xana holds the printing server for the CIF Lab. The program used for this is CUPS (Common Unix Printing System). First, update aptitude:
<pre>   
  aptitude update

</pre>Then you can go ahead installing the CUPS program:


<pre>  aptitude install cups cups-client

</pre>CUPS uses a browser interface for configuration. As we are doing this from a server, it is best to install lynx (a text browser), rather than installing both Firefox and X11.


<pre>  aptitude install lynx-cur

</pre>Then you need to navigate to the browser setup page:


<pre>  lynx http://localhost:631/

</pre>Which will take you to the configuration page for CUPS. From here, navigate to the Administration link. Once there, navigate to the "Add Printer" link. You will be prompted for a username and password. This is simply the username and password you are using for Xana. From here, the server will search the network for available printers and display them under "Discovered Network Printers". Choose your relevant printer (ie. Brother HL-2270). Next, simply follow the steps to setting up the printer. Be sure to NOT share the printer at this time.


Next, we need to install and configure samba to allow our Windows machines to access the printer through CUPS. 

<pre>  aptitude install samba

</pre>Now we need to edit our CUPS configuration file at "/etc/cups/cupsd.conf". First change the "Listen localhost:631" field to:


<pre>  Listen localhost:631
  Listen ###.###.220.31

</pre>Next, add the following configs to the file after the "#Restrict access to the server..." line:


<pre>  <Location />
   Order deny,allow
   Deny from all
   Allow 127.0.0.1
   Allow 192.168.1.* 
   Allow ###.###.220.30
   Allow ###.###.220.31
  </Location>

</pre>This will allow only computers on the Lab network to print to the printer through CUPS.


Change the <code>JobPrivateAccess default</code> and <code>JobPrivateValues default</code> lines under <code><Policy default></code> and <code><Policy authenticated></code> to this:
<pre> JobPrivateAccess all
 JobPrivateValues none

</pre>Edit <tt>/etc/cups/printers.conf</tt> and change every occurrence of <code>QuotaPeriod 0</code> to <code>QuotaPeriod 604800</code> and every occurrence of <code>PageLimit 0</code> to <code>PageLimit 300</code>. This will set a 300 pages per week quota for each printer.


Next, we need to restart the CUPS server to apply our changes:

<pre>  service cups restart

</pre>Go the the lab machines, log in as the local administrative account each time (NOT ON CIF DOMAIN!!!) and add the printer to each of the computers. You will install a network printer and point to:


<pre>  http://xana:631/printers/Brother_HL-2270DW_series

</pre>
#### Printer Status

First, we'll need an SMTP server to send notification emails and a web server to serve the printer status online. On Arch, you can install them with this:
<pre> pacman -S git postfix lighttpd cronie
 systemctl start cronie.service
 systemctl enable cronie.service
 systemctl start postfix.service
 systemctl enable postfix.service
 systemctl start lighttpd.service
 systemctl enable lighttpd.service 

</pre>Now, clone our printer status repository:

<pre> cd /
 git clone https://github.com/CIF-Rochester/printer_status.git
 mkdir /srv/http/printer_status
 cp printer_status/settings-sample.py printer_status/settings.py

</pre>Edit <tt>/printer_status/settings.py</tt> and make the following changes:

* The output file should be /srv/http/printer_status/index.html

Create a CRON job that runs this script every minute. First run
<pre> crontab -e
</pre>And then enter the following

<pre> * /1 * * * * /printer_status/printer_status

</pre>
## If Using Arch

Currently, in the interest of being able to use gigabit ports, our current configuration uses Arch Linux, as Debian did not work well with our gigabit PCI card. In this section, we will note configuration differences when using Arch over Debian:

### DHCP for Lab
To download the server:

<pre>  pacman -S dhcpd

</pre>The config file to edit is "/etc/dhcpd.conf" rather than "/etc/dhcp/dhcpd.conf" and make the following change:


<pre>  option domain-name "cif.rochester.edu";
  option domain-name-servers ###.151.220.31, ###.151.220.30;
  option subnet-mask 255.255.255.0;
  option routers 192.168.1.1;
  subnet 192.168.1.0 netmask 255.255.255.0 {
       authoritative;
       interface enp5s2;
       range 192.168.1.128 192.168.1.250;
    }

</pre>There is no "/etc/default/isc-dhcp-server" file, though the above makes it redundant. You can then start the service and enable it at boot with:


<pre>  systemctl start dhcpd4.service
  systemctl enable dhcpd4.service

</pre>
### IP Forwarding

First, grab the userland files for arch with:

<pre>  pacman -S iptables

</pre>The process is a bit different here. Place the instructions above in a file named "ipforwarding.sh" in the folder "/etc/iptables" and make it executable. Then execute the file. Then run the command:


<pre>  iptables-save > /etc/iptables/iptables.rules

</pre>Which will save the rules you just entered into the rules file. This will then be run every time iptables is run. To start and add to boot:


<pre>  systemctl start iptables
  systemctl enable iptables

</pre>
### CUPS and Printing

Install the files with pacman:

<pre>  pacman -S cups ghostscript gsfonts gutenprint libcups

</pre>Then activate cups and allow it to start at boot with the following:


<pre> systemctl enable org.cups.cupsd.service
 systemctl daemon-reload
 systemctl start org.cups.cupsd.service

</pre>Then install lynx:


<pre>  pacman -S lynx

</pre>From here, the process should be the same as above.

