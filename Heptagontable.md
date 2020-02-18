## Information
* IP = `###.###.220.10`
* Purpose = Public Linux server, web hosting, database storage
* OS = Ubuntu 15.04
* Model = IBM eserver xSeries 346
* Architecture = x86_64
* Predecessor = [[Hexagontable]]
* Processor = Two 3.4GHz Intel Xeon
* Memory = 12GB DDR2
* Disc Drives = DVD-ROM
* Floppy Drives = 3.5 Floppy drive
* Storage = ~260GB RAID 5 Array

## Setup
### OS Installation
Install Ubuntu from the mini installation CD. This will give you a console-based installer which downloads the latest packages and gives you finer control over what is installed.

For partitioning:
* Select "Guided - use entire disk and set up LVM"
  * Select the drive to use
  * Select "All files in one partition"

For software selection:
* Select only OpenSSH Server

### Control Fan Speed
The IBM eServer will run at full blast until these steps are taken to control the CPU fans appropriately. The sensors are IPMI sensors, which are not supported by common fan control software such as the <tt>fancontrol</tt> package. Enable the IPMI modules and install OpenIPMI and <tt>ipmitool</tt> to read and write IPMI information:
<pre> apt-get install openipmi ipmitool
 modprobe ipmi_msghandler
 modprobe ipmi_devintf
 modprobe ipmi_si

</pre>Then, send a cold reset to the BMC to spin down the fans as appropriate:

<pre> ipmitool bmc reset cold

</pre>To keep this persistent on reboot, create <tt>/etc/init.d/bmc-reset</tt> with the following contents:

<pre> #!/bin/sh
 ###BEGIN INIT INFO
 #Provides:     bmc-reset
 #Required-Start:  $local_fs
 #Required-Stop:
 #Should-Start:
 #Default-Start:   S
 #Default-Stop:
 #Short-Description: Performs a warm BMC reset to quiet the fans.
 #Description:    Performs a warm BMC reset to quiet the fans.
 ###END INIT INFO
 
 modprobe ipmi_msghandler
 modprobe ipmi_devintf
 modprobe ipmi_si
 ipmitool bmc reset cold

</pre>Make it executable and run it on boot with

<pre> chmod +x /etc/init.d/bmc-reset
 insserv bmc-reset

</pre>
### Kerberos Setup

Install Heimdal kerberos with
<pre> apt-get install krb5-config libpam-heimdal heimdal-clients

</pre>Configure Kerberos by editing <tt>/etc/krb5.conf</tt>.


Ensure that the value of <tt>default_realm</tt> is <tt>CIF.ROCHESTER.EDU</tt> under <tt>[libdefaults]</tt>

Under <tt>[realms]</tt>, delete all entries and add the following:
<pre> CIF.ROCHESTER.EDU = {
 	kdc = kerberos.cif.rochester.edu
 	admin_server = kerberos.cif.rochester.edu
 }

</pre>Under <tt>[domain_realm]</tt>, delete all entries and add the following:

<pre> cif.rochester.edu = CIF.ROCHESTER.EDU
 .cif.rochester.edu = CIF.ROCHESTER.EDU

</pre>At the bottom, add:

<pre> [appdefaults]
   forwardable = true
   pam = {
     minimum_uid = 1000
     CIF.ROCHESTER.EDU = {
       ignore_k5login = true
     }
   }

</pre>Create a keytab for the server by following the steps at [[Kerberizing Linux#Obtaining_a_Server_Keytab]].


### LDAP Setup
Set up LDAP for login by installing NSS with
<pre> apt-get install libnss-ldapd libsasl2-modules-gssapi-heimdal

</pre>When asked, enter the following:

* LDAP server URI: <tt>ldap://labmistress.cif.rochester.edu/</tt>
* LDAP server search base: <tt>ou=people,dc=cif,dc=rochester,dc=edu</tt>
* Name services to configure: <tt>group</tt>, <tt>hosts</tt>, <tt>passwd</tt>, and <tt>shadow</tt>.

### AFS Setup
Install the AFS client with
<pre> apt-get install openafs-client openafs-krb5

</pre>When asked, enter the following:

* AFS cell: <tt>cif.rochester.edu</tt>
* Cache size: <tt>3705000</tt>

Create a disk image for the AFS cache:
<pre> cd /var/cache
 dd if=/dev/zero of=openafs.img bs=10M count=410  #(~4.1 GB partition)
 mkfs.ext4 -F openafs.img
 sh -c "echo '/var/cache/openafs.img /var/cache/openafs ext4 defaults,loop 0 2' >> /etc/fstab"
 tune2fs -c 0 -i 0 -m 0 openafs.img
 mount /var/cache/openafs

</pre>Install the AFS PAM module to acquire AFS tokens on login

<pre> apt-get install libpam-afs-session

</pre>Start AFS with

<pre> service openafs-client start

</pre>
### Web Hosting Setup

Compile k5start against Heimdal Kerberos (not in the Debian repositories)
<pre> apt-get install heimdal-dev
 wget http://archives.eyrie.org/software/kerberos/kstart-4.1.tar.gz
 tar zxvf kstart-4.1.tar.gz
 cd kstart-4.1
 ./configure --with-aklog=`which aklog` --enable-setpag #--enable-setpag may be unnecessary, don't know
 make
 make install

</pre>Acquire the <tt>ptable_apache.keytab</tt> file from [[Labmaster]] and place it at <tt>/etc/ptable_apache.keytab</tt> on Heptagontable.


Configure Apache to use k5start by adding the following to the bottom of <tt>/etc/apache2/envvars</tt>:
<pre> ##Use k5start to serve from AFS
 export APACHE_ARGUMENTS='-D NO_DETACH'
 export KSTART_CMD='/usr/local/bin/k5start -b -m 640 -K 10 -t -f /etc/ptable_apache.keytab ptableapache --'

</pre>In <tt>/usr/sbin/apache2ctl</tt> change all occurrences of <code>$HTTPD ${APACHE_ARGUMENTS} -k $ARGV</code> to <code>$KSTART_CMD $HTTPD ${APACHE_ARGUMENTS} -k $ARGV</code> **Note: this will need to be performed every time there is an update to Apache!**


In <tt>/etc/init.d/apache2</tt> change
<pre> #Required-Start:  $local_fs $remote_fs $network $syslog $named
 #Required-Stop:   $local_fs $remote_fs $network $syslog $named
</pre>to

<pre> #Required-Start:  $local_fs $remote_fs $network $syslog $named openafs-client
 #Required-Stop:   $local_fs $remote_fs $network $syslog $named openafs-client

</pre>Enable per-user hosting with

<pre> a2enmod userdir

</pre>Edit <tt>/etc/apache2/apache2.conf</tt> and add the following:

<pre> <Directory /afs>
     Options FollowSymLinks
     AllowOverride None
     Require all granted
 </Directory>

</pre>In <tt>/etc/apache2/mods-available/userdir.conf</tt> change <code>UserDir public_html</code> to <code>UserDir /afs/cif.rochester.edu/user/* /public_html</code>


Install PHP with
<pre> apt-get install php5 libapache2-mod-php5

</pre>Enable PHP for users by editing <tt>/etc/apache2/mods-availiable/php5.conf</tt> and commenting out the following:

<pre> <IfModule mod_userdir.c>
   <Directory /home/* /public_html>
     php_admin_value engine Off
   </Directory>
 </IfModule>

</pre>Restart Apache to make the changes take effect with

<pre> service apache2 restart

</pre>
### Database Setup

Because of potential licensing issues with MySQL, we have decided to go with the fully open source drop-in replacement MariaDB.
<pre> apt-get install mariadb-server

</pre>Configure a password for the root user by running

<pre> mysql_secure_installation

</pre>Enable remote connections by commenting out the <tt>bind-address</tt> line in <tt>/etc/mysql/mariadb.conf.d/mysqld.cnf</tt>


Create a database user for [[Web1]] and [[Webplusplus]] by entering the MariaDB command prompt with <code>sudo mysql -u root -p</code> and entering the following for both <tt>cif.rochester.edu</tt> and <tt>webplusplus.cif.rochester.edu</tt>:
<pre> CREATE USER 'useradmin'@'webplusplus.cif.rochester.edu' IDENTIFIED BY '<THE-PASSWORD>';
 GRANT ALL PRIVILEGES ON * .* TO 'useradmin'@'webplusplus.cif.rochester.edu' WITH GRANT OPTION;
 CREATE USER 'useradmin'@'web1.cif.rochester.edu' IDENTIFIED BY '<THE-PASSWORD>';
 GRANT ALL PRIVILEGES ON * .* TO 'useradmin'@'web1.cif.rochester.edu' WITH GRANT OPTION;

</pre>Restart MariaDB for the changes to take effect

<pre> service mysql restart

</pre>
### Kerberizing Logins

See [[Kerberizing_Linux]].
