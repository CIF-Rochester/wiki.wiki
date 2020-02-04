Hexagontable was a previous server used to provide shell logon to members with CIF accounts. It has been replaced by [[Heptagontable]].

It connected to our [[cifafs|AFS server]] and used our [[labmaster|LDAP server]] to authenticate users. This server was set up by [[User:Tdegenko]] on the UR Cisco Switch, and it had a static IP address of `###.###.220.10` and public hostname of hexagontable.cif.rochester.edu. It also had several other hostnames that point to it, including ptable.cif.rochester.edu, squaretable.cif.rochester.edu, and pentagontable.cif.rochester.edu (due to this server's special naming scheme).

## Current Issues
* Seems to take a while to login

## Hardware
* To be completed in [[Inventory Project]]

## Software

### Debian Install Process

select install

<pre>  language: english
  location US
  kaymap:American English
  hostname: hexagontable
  domain name: cif.rochester.edu
  root pass: whatever you want the pass to be
  timezone: eastern
  partitioning: whatever you want (I useed guided use entire disk and set up LVM)
  partitioning scheme: all files in one partition
  enable mirror access for the installer, select one in the US (duh)
  software selection: select web server, SQL server,and file server

</pre>set static ip by replacing the following lines in /etc/network/interfaces:

<pre>  iface eth0 inet dhcp
</pre>with:

<pre>  iface eth0 inet static
    address ###.###.220.10
    netmask 255.255.255.0
    gateway ###.###.220.250
</pre>run:

<pre>  apt-get install krb5-config libpam-heimdal heimdal-clients
</pre>to install kerberos


configure kerberos by adding the following lines to /etc/krb5.conf:
<pre>  [libdefaults]
    default_realm = CIF.ROCHESTER.EDU
    allow_weak_crypto = yes
    krb4_config = /etc/krb.conf
    krb4_realms = /etc/krb.realms
    kdc_timesync = 1
    ccache_type = 4
    forwardable = true
    proxiable = true
  [realms]
    CIF.ROCHESTER.EDU = {
        kdc = kerberos.cif.rochester.edu
        admin_server = kerberos.cif.rochester.edu
    }
  [appdefaults]
    forwardable = true
    pam = {
      minimum_uid = 1000
      ignore_k5login=true
    }


</pre>Generate a keytab for the server:


on labmaster

create a user named hexagontable, with a loginname hexagontable

then logged in as CIFAdmin open the command prompt and run:

<pre>  setspn -A host/hexagontable.cif.rochester.edu hexagontable

</pre>to create a link between the active directoy entry and the kerberose name then run:


<pre>  ktpass -out C:\Users\CIFAdmin\Desktop\hexagontable.keytab -princ host/hexagontable.cif.rochester.edu@CIF.ROCHESTER.EDU -mapuser hexagontable -pass [password] -pType KRB5_NT_PRINCIPAL -crypto DES-CBC-MD5 -DesOnly

</pre>copy resulting keytable to 


/etc/krb5.keytable on hexagontable

open Active User Directory Users and Computers

select cif.rochester.edu -> people

rightclick and select properties

select security

click add, and enter the name hexagon table then click check names then ok

click advanced

find the entry for hexagontable and click edit

in the apply to dropdown select "Decendant InetOrgPerson objects" and tick read all properties

then click ok, then apply.


set up ldap for login

install nss:

<pre>  apt-get install libnss-ldapd

</pre>in /etc/nslcd.conf set ldap server to:


<pre>  uri ldap://###.###.220.30

</pre>set search base to:


<pre>  ou=people,dc=cif,dc=rochester,dc=edu

</pre>set binddn to:


<pre>  CN=hexagontable,OU=Special Users,DC=cif,DC=rochester,DC=edu

</pre>and set bindpw to the ldap/kerberos password for hexagontable 


edit /etc/nsswitch.conf to add ldap tp the services you want enabled (group,shadow,passwd,hosts):

<pre>  passwd:     files ldap
  group:     files ldap
  shadow:     files ldap
  hosts:     files mdns4_minimal [NOTFOUND=return] dns mdns4 ldap

</pre>you may need to update some of the files in /etc/pam.d/ to have pam_krb5 as sufficient or required, but most of that should have been done automatically during install


set up AFS, install:

<pre>  apt-get install openafs-client openafs-krb5

  AFS cell:
  cif.rochester.edu
  cache size:
  something reasonable (in kilobites):
  3705000
  run afs now and at boot? NO
  lookup afs cells in dns? yes
  Encrypt authenticated trafic? yes
  Dynamicaly generaate contense of /afs? yes
  use fakestat? yes

</pre>create a disk image for AFS cache


<pre>  cd /var/cache
  dd if=/dev/zero of=openafs.img bs=10M count=410  #(~4.1 GB partition)
  mkfs.ext4 openafs.img
  sh -c "echo '/var/cache/openafs.img /var/cache/openafs ext4 defaults,loop 0 2' >> /etc/fstab"
  tune2fs -c 0 -i 0 -m 0 openafs.img
  mount /var/cache/openafs

</pre>then tell openafs-client to run at boot:


<pre>  dpkg-reconfigure openafs-client

</pre>give the same ansers exepet for answer yes to run now and at boot.


you may need to reboot to get openAFS running correctly

install the AFS PAM module to aquire afs tokens on logon

<pre>  sudo apt-get install libpam-afs-session

</pre>edit /etc/pam.d/common-auth and ensure it contains a line for pam_afs_session


do the same for /etc/pam.d/common-session

### Webhosting Set Up

get k5start compiled against the heimdal librarys (not in the debian reps sadly)

<pre>  apt-get install heimdal-dev

</pre>get the k5start sources:


<pre>  wget http://archives.eyrie.org/software/kerberos/kstart-4.1.tar.gz
  tar -zxvf kstart-4.1.tar.gz 

</pre>build them:


<pre>  cd kstart-4.1
  ./configure --with-aklog=/usr/bin/aklog --enable-setpag 
  #--enable-set-pag may not be necesary. Don't know
  make
  make install

</pre>and configure apache2 to use k5start


add the followinf lines to /etc/apache2/envvars:

<pre>  ##K5start stuff for serving afs
  export APACHE_ARGUMENTS='-D NO_DETACH'
  export KSTART_CMD='/usr/local/bin/k5start -b -m 640 -K 10 -t -f /root/ptable_apache.keytab ptableapache --'

</pre>and in /usr/sbin/apache2ctl change:


<pre>  $HTTPD ${APACHE_ARGUMENTS} -k $ARGV

</pre>to:


<pre>  $KSTART_CMD $HTTPD ${APACHE_ARGUMENTS} -k $ARGV

</pre>and:


<pre>  #Required-Start:  $local_fs $remote_fs $network $syslog $named
  #Required-Stop:   $local_fs $remote_fs $network $syslog $named

</pre>to:


<pre>  #Required-Start:  $local_fs $remote_fs $network $syslog $named openafs-client
  #Required-Stop:   $local_fs $remote_fs $network $syslog $named openafs-client

</pre>install the apache webserver:


<pre>  apt-get install apache2

</pre>enable peruser hosting:


<pre>  a2enmod userdir

</pre>in /etc/apache2/mods-enabled/userdir.conf:


set Directory to /afs/cif.rochester.edu/users/* /public_html

install php:

<pre>  apt-get install php5 libapache2-mod-php5

</pre>and enable it for users webspace by comenting th following lines in /etc/apache2/mods-availiable/php5.conf:


<pre>  #<IfModule mod_userdir.c>
  #  <Directory /home/* /public_html>
  #    php_admin_value engine Off
  #  </Directory>
  #</IfModule>

</pre>restart apache so changes take effect: 


<pre>  service apache2 restart

</pre>
### Database Setup

Because of potential licensing issues with MySQL, we have decided to go with the fully open source drop-in replacement MariaDB. A package is not quite available on Debian 7 Wheezy, so the following steps must be taken. In future Debian versions there will simply be a <tt>mariadb-server</tt> package. MariaDB 5.5 and versions below 5.5 are designed to be fully compatible with the equivalent MySQL version. MariaDB 10.0 introduces new features and may not be fully compatible with future releases of MySQL.
<pre> apt-get install python-software-properties
 apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 0xcbcb082a1bb943db

</pre>When asked about automatically updating software, say no. Now create <tt>/etc/apt/sources.list.d/mariadb.list</tt> with the following contents:

<pre> deb http://mirror.jmu.edu/pub/mariadb/repo/5.5/debian wheezy main
 deb-src http://mirror.jmu.edu/pub/mariadb/repo/5.5/debian wheezy main

</pre>Run <code>apt-get update</code> and then <code>apt-get install mariadb-server</code> to install MariaDB. Then enable remote connections by commenting out the <tt>bind-address</tt> line in <tt>/etc/mysql/my.cnf</tt>


Create a database user for [[Web1]] and [[Webplusplus]] by entering the MariaDB command prompt with <code>mysql -u root -p</code> and entering the following for both <tt>cif.rochester.edu</tt> and <tt>webplusplus.cif.rochester.edu</tt>:
<pre>CREATE USER 'useradmin'@'webplusplus.cif.rochester.edu' IDENTIFIED BY '<THE-PASSWORD>';
GRANT ALL PRIVILEGES ON * .* TO 'useradmin'@'webplusplus.cif.rochester.edu' WITH GRANT OPTION;
CREATE USER 'useradmin'@'cif.rochester.edu' IDENTIFIED BY '<THE-PASSWORD>';
GRANT ALL PRIVILEGES ON * .* TO 'useradmin'@'cif.rochester.edu' WITH GRANT OPTION;</pre></code>
