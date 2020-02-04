# Info
* IP = `###.###.220.3`
* Purpose = Miscellaneous web server; memcached, WebKDC
* Kerberized logins = Yes
* AFS client = No
* VM host = Sunstorm
* OS = Debian 7.4

Magi is a multi-purpose web server VM on [[Sunstorm]]
used for WebKDC authentication for WebAuth logins.

Setup
-----

### VM Setup

-   Copy the `XenVMs/Skeleton.cfg` file as `XenVMs/Magi.cfg`
-   Create the LVM partition with `lvcreate -L15360 -nMagi Primary`
-   Modify `XenVMs/magi.cfg`
    -   Set `name = "Magi"`
    -   Set `disk = ['phy:/dev/Primary/Magi,xvda,w']`
    -   Set `extra = "Magi/exit/always_halt=true -- console=hvc0"`
    -   Comment out `bootloader = "pygrub"`
-   Run `xm create magi.cfg` to "turn on" the virtual machine

### Debian OS Setup

Run `xm console Magi` on Sunstorm to enter the VM console for the Magi
system. You can exit the console and return to Sunstorm at any time by
pressing `ctrl-\]`. Configuration options not explicitly stated
here should be intuitive.

-   The installer claimed it could not find a default route for
    connecting to the internet
    -   Select "no" when asked about continuing without a default
        route
    -   Select "Configure the network manually"
    -   IP Address: `###.###.220.3`
    -   Netmask: `255.255.255.0`
    -   Gateway: `###.###.220.250`
    -   Nameserver: `###.###.220.30 ###.###.220.31 8.8.8.8` (only the
        first three will be put in `/etc/resolv.conf`)
-   Hostname: `magi`
-   Domain Name: `cif.rochester.edu`
-   Full name for new user: `The Magi`
-   Username for the new user: `magi`
-   Partition Disks
    -   Select "Guided - use entire disk and set up LVM"
        -   Select the drive to use
        -   Select "All files in one partition"
-   Software Selection
    -   Select only Web server, SSH Server, and Standard System
        Utilities
        -   Do not select SQL database because it installs PostgreSQL,
            we would want MySQL if we needed a database
-   Install the GRUB boot loader on a hard disk
    -   Install GRUB to the master boot record

On Sunstorm, edit `XenVMs/magi.cfg` again to comment out the kernel,
ramdisk, and extra lines under the heading that says to comment them out
after installation. Then restart the VM with the new config by running
the following on Sunstorm:

```
xm destroy Magi
xm create XenVMs/magi.cfg
```

#### Debian Configuration

##### Required

NTP is necessary to keep the system clock close to that of the Kerberos
server, or else there may be issues.

```
sudo apt-get install ntp
```

##### Optional/Recommended

Debian did not come with the `sudo` command out of the box, so it must
be installed and the `magi` user must be given sudo permissions. Perform
the following as the root user:

```
apt-get install sudo
adduser magi sudo
```

If you were logged in as the `magi` user while doing this, you
may need to log out before you can use `sudo`.

Debian does not come with a full version of Vim out of the box. Install
it by removing the "tiny" version and installing vim.

```
sudo apt-get --purge remove vim-tiny
sudo apt-get install vim
```

It is recommended to install `screen` for persistent SSH sessions and
for its multiplexing functionality (having multiple "windows" in a
single SSL session).

```
sudo apt-get install screen
```

Some configuration options for `screen` can be specified to make it
friendlier to use. Edit `/etc/screenrc`:

-   Uncomment `#startup_message off` to disable the startup message
    every time
-   Change `hard status off` to `hard status on`. This will show all
    open windows at the bottom.
    -   Add `hard status alwayslastline` under that
    -   Comment the line `hardstatus string "%h%? users: %u%?"` and add
        `hardstatus string "%w"`

### Apache Setup

Enable the Apache SSL module with `sudo a2enmod ssl`. Then create the
`/etc/apache2/ssl.crt/` directory and place the chain certificate
(`__cif_rochester_edu_interm.cer`) in that directory. Place the
certificate (`__cif_rochester_edu_cert.cer`) and private key
(`private_key.pem`) in `/etc/ssl/certs/` and `/etc/ssl/private/`
respectively.

Configure the server to always use SSL by changing
`/etc/apache2/sites-available/default` to the following:

```
<VirtualHost *:80>
    ServerName magi.cif.rochester.edu
    DocumentRoot /var/www
    Redirect permanent / https://magi.cif.rochester.edu/
</VirtualHost>
```

Configure Apache SSL by editing
`/etc/apache2/sites-available/default-ssl`:

-   Change `<VirtualHost _default_:80>` to `<VirtualHost *:80>`
-   Add `ServerName magi.cif.rochester.edu` above the `ServerAdmin` line
-   Change `ServerAdmin webmaster@localhost` to
    `ServerAdmin techdirector@cif.rochester.edu`
-   Change `AllowOverride None` to `AllowOverride All AuthConfig` under
    the <Directory /var/www/> block
-   Add
    `SSLCertificateChainFile /etc/apache2/ssl.crt/__cif_rochester_edu_interm.cer`
    under `#SSLCertificateChainFile /etc/apache2/ssl.crt/server-ca.crt`

Also change the default snakeoil configuration lines

```
SSLCertificateFile    /etc/ssl/certs/ssl-cert-snakeoil.pem
SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
```

to use our own certificates

```
SSLCertificateFile    /etc/ssl/certs/__cif_rochester_edu_cert.cer
SSLCertificateKeyFile /etc/ssl/private/private_key.pem
```

Enable this SSL configuration by running `sudo a2ensite default-ssl`.

Edit `/etc/apache2/ports.conf`

-   Add `NameVirtualHost *:443` in the `<IfModule mod_ssl.c>` block

### WebKDC and Weblogin Setup

The WebKDC acts as a server for WebAuth clients. The WebKDC uses
Kerberos to authenticate users, while Weblogin provides the web-based
front-end for users to log in from.

Install the WebKDC and Weblogin packages with
`sudo apt-get install libapache2-webkdc webauth-weblogin`

-   Documentation for setting up the WebKDC can be found with
    `zless /usr/share/doc/libapache2-webkdc/README.Debian`
-   Documentation for setting up Weblogin can be found with
    `zless /usr/share/doc/webauth-weblogin/README.Debian.gz`

#### WebKDC Keytab

Obtain a Kerberos keytab for the WebKDC. This can be done on
[[Labmaster]] by going to Active Directory Users and
Computers → cif.rochester.edu → Special Users to add a new user with the
full name `webkdc` and logon name `webkdc/weblogin.cif.rochester.edu`.
Then run the following commands from the command line on
[[Labmaster]] to create the keytab (you may need to
be logged in as the CIFAdmin user to execute these commands, otherwise
errors may occur):

```
setspn -S webkdc/weblogin.cif.rochester.edu webkdc
ktpass -out C:\Users\CIFAdmin\Desktop\webkdc.keytab -princ webkdc/weblogin.cif.rochester.edu@CIF.ROCHESTER.EDU -mapuser webkdc -pass * -pType KRB5_NT_PRINCIPAL -crypto All
```

This creates a keytab containing the key in every available encryption
type for maximum compatibility. This may or may not be a terrible idea.

The keytab should then be put on Magi and symlinked to
`/etc/webkdc/keytab`. Then make it readable by the web server:

```
sudo mkdir /etc/apache2/keytabs # Place the keytab in this directory
sudo ln -s /etc/apache2/keytabs/<webkdc-keytab-file> /etc/webkdc/keytab
sudo chgrp www-data /etc/webkdc/keytab
sudo chmod 640 /etc/webkdc/keytab
```

#### Securing Weblogin

A self-signed certificate should be created to securely communicate
between a WebAuth client and the WebKDC. The certificates for this can
be created on the WebKDC server with the following:

```
mkdir /etc/ssl/self-signed
openssl req -new -x509 -days 36500 -nodes -out /etc/ssl/self-signed/weblogin.pem -keyout /etc/ssl/self-signed/weblogin.key
```

#### Weblogin VirtualHost

Create a virtualhost for `weblogin.cif.rochester.edu`. Create
`/etc/apache2/sites-available/weblogin` with the following contents:

```
<VirtualHost *:80>
    ServerName weblogin.cif.rochester.edu
    DocumentRoot /var/www/weblogin
    Redirect permanent / https://weblogin.cif.rochester.edu/
</VirtualHost>

<VirtualHost *:443>
        ServerName weblogin.cif.rochester.edu
        ServerAdmin techdirector@cif.rochester.edu

        DocumentRoot /var/www/weblogin

    # Useful for debugging
    WebKdcDebug on
    #LogLevel debug

        ErrorLog ${APACHE_LOG_DIR}/ssl_error_log.weblogin

        <IfModule log_config_module>
                TransferLog ${APACHE_LOG_DIR}/ssl_access_log.weblogin
        </IfModule>

        <Directory "/usr/share/weblogin">
                AllowOverride None
                Options +ExecCGI
                SSLRequireSSL
                Order allow,deny
                Allow from all
        </Directory>

        ScriptAlias /login "/usr/share/weblogin/login.fcgi"
        ScriptAlias /logout "/usr/share/weblogin/logout.fcgi"

        Alias /help.html "/var/www/weblogin/templates/help.html"
        Alias /images/ "/var/www/weblogin/images/"

        <Location "/webkdc-service">
                SSLRequireSSL
                SetHandler webkdc
        </Location>

        <Location "/login">
                order allow,deny
                allow from all
        </Location>

        ## SSL Engine Switch:
        # Enable/Disable SSL for this virtual host.
        SSLEngine on

        # Use these self-signed certificates if a valid certificate for this subdomain is not available
        #SSLCertificateFile /etc/ssl/self-signed/weblogin.pem
        #SSLCertificateKeyFile /etc/ssl/self-signed/weblogin.key

        SSLCertificateFile /etc/ssl/certs/__cif_rochester_edu_cert.cer
        SSLCertificateKeyFile /etc/ssl/private/private_key.pem
        SSLCertificateChainFile /etc/apache2/ssl.crt/__cif_rochester_edu_interm.cer

        # OptRenegotiate:
        # This enables optimized SSL connection renegotiation handling when SSL
        # directives are used in per-directory context.
        #SSLOptions +FakeBasicAuth +ExportCertData +StrictRequire
        <FilesMatch "\.(cgi|shtml|phtml|php)$">
                SSLOptions +StdEnvVars
        </FilesMatch>

        <Directory "/var/www/localhost/cgi-bin">
                SSLOptions +StdEnvVars
        </Directory>

        ## ssl-accurate-shutdown:
        # This forces an accurate shutdown when the connection is closed, i.e. a
        # SSL close notify alert is send and mod_ssl waits for the close notify
        # alert of the client. This is 100% SSL/TLS standard compliant, but in
        # practice often causes hanging connections with brain-dead browsers. Use
        # this only for browsers where you know that their SSL implementation works
        # correctly.
        # Notice: Most problems of broken clients are also related to the HTTP
        # keep-alive facility, so you usually additionally want to disable
        # keep-alive for those clients, too. Use variable "nokeepalive" for this.
        # Similarly, one has to force some clients to use HTTP/1.0 to workaround
        # their broken HTTP/1.1 implementation. Use variables "downgrade-1.0" and
        # "force-response-1.0" for this.
        <IfModule setenvif_module>
                BrowserMatch ".*MSIE.*" \
                nokeepalive ssl-unclean-shutdown \
                downgrade-1.0 force-response-1.0
        </IfModule>
</VirtualHost>
```

Enable this virtual host with `sudo a2ensite weblogin`

Because of the limitations of using named virtual hosts with self signed
certificates, the general Magi SSL virtual host should be disabled until
we can use a solution that does not require self signed certificates.
Disable the general SSL configuration for now with
`sudo a2dissite default-ssl`.

#### WebKDC token.acl

The next step is to configure `/etc/webkdc/token.acl`. Change the file
contents to this:

```
# If uncommented, this would let anyone with a krb5 webauth/*@example.com
# principal to get an id token (perform basic authentication).
#krb5:webauth/*@example.com id

krb5:webauth/*@CIF.ROCHESTER.EDU id

krb5:webauth/web1.cif.rochester.edu@CIF.ROCHESTER.EDU cred krb5 krbtgt/cif.rochester.edu@CIF.ROCHESTER.EDU
krb5:webauth/web1.cif.rochester.edu@CIF.ROCHESTER.EDU cred krb5 ldap/cif.rochester.edu@CIF.ROCHESTER.EDU
krb5:webauth/web1.cif.rochester.edu@CIF.ROCHESTER.EDU cred krb5 afs/cif.rochester.edu@CIF.ROCHESTER.EDU

krb5:webauth/webplusplus.cif.rochester.edu@CIF.ROCHESTER.EDU cred krb5 krbtgt/cif.rochester.edu@CIF.ROCHESTER.EDU
krb5:webauth/webplusplus.cif.rochester.edu@CIF.ROCHESTER.EDU cred krb5 ldap/cif.rochester.edu@CIF.ROCHESTER.EDU
krb5:webauth/webplusplus.cif.rochester.edu@CIF.ROCHESTER.EDU cred krb5 afs/cif.rochester.edu@CIF.ROCHESTER.EDU
```

Enable the WebKDC Apache module by running `sudo a2enmod webkdc`

#### Weblogin Templates

Copy the Weblogin template files to the `weblogin` directory of the
document root of the web server with
`sudo cp -r /usr/share/weblogin/generic /var/www/weblogin`

Weblogin requires fastcgi to be installed. Install it with
`sudo apt-get install libapache2-mod-fcgid` and then enable fastcgi with
`sudo a2enmod actions fcgid`

#### webkdc.conf

Edit `/etc/webkdc/webkdc.conf` as below. Documentation on the
`/etc/webkdc/webkdc.conf` file can be found with
`zless /usr/share/doc/webauth-weblogin/weblogin-config.gz`

-   Set `$TEMPLATE_PATH` to `/var/www/weblogin/templates`
-   Add
    `$URL = 'https://weblogin.cif.rochester.edu/webkdc-service/';`
-   Add `$EXPIRING_PW_URL = '/pwchange';`

Added the following lines to the bottom of the file:

```
# For GSSAPI / SPNEGO
$REMUSER_ENABLED = 1;
$REMUSER_EXPIRES = 60 * 60 * 12;
$REALM = 'CIF.ROCHESTER.EDU';
$WEBKDC_PRINCIPAL = 'webkdc/weblogin.cif.rochester.edu@CIF.ROCHESTER.EDU';
$BYPASS_CONFIRM = 1;
```

Added the following lines to the top of the file in case a valid
certificate for the webkdc is not available:

```
# Prevents `post to webkdc failed` error when using a self-signed cert
#$ENV{PERL_LWP_SSL_VERIFY_HOSTNAME} = 0;
# If the wildcard cert has expired, use this self-signed certificate
#$ENV{PERL_LWP_SSL_CA_FILE} = '/etc/ssl/self-signed/weblogin.key';
```

Finally, Apache can be restarted to apply these modifications with
`sudo service apache2 restart`

#### Kerberos

Install Heimdal Kerberos for use with the WebKDC. Keep in mind that the
`libkrb5-26-heimdal` package might be `libkrb5-27-heimdal` or some such
in the future.

```
sudo apt-get install krb5-config libkrb5-26-heimdal libpam-heimdal heimdal-clients heimdal-kcm
```

Configure Kerberos by editing `/etc/krb5.conf`.

Ensure that the value of `default_realm` is `CIF.ROCHESTER.EDU` under
`[libdefaults]`

Under `[libdefaults]`, add `allow_weak_crypto = true` This allows our
AFS keytab encryption type to be recognized by the WebKDC.

Under `[realms]`, delete all entries and add the following:

```
CIF.ROCHESTER.EDU = {
   kdc = kerberos.cif.rochester.edu
   admin_server = kerberos.cif.rochester.edu
}
```

Under `[domain_realm]`, delete all entries and add the following:

```
cif.rochester.edu = CIF.ROCHESTER.EDU
.cif.rochester.edu = CIF.ROCHESTER.EDU
```

You can verify that Kerberos is working by authenticating as the WebKDC
principle.

```
sudo kinit -k -t /etc/webkdc/keytab webkdc/weblogin.cif.rochester.edu@CIF.ROCHESTER.EDU
```

#### AFS Keytab

Acquire the AFS keytab and copy it into `/etc/webkdc/keytab` using
`sudo ktutil copy /path/to/afs.keytab /etc/webkdc/keytab` The AFS keytab
can then be removed once this is completed.

### Memcached Setup

Install memcached. Magi will now function as a memcached server over
port 11211.

```
apt-get install memcached
```

Edit `/etc/memcached.conf` and change `-l 127.0.0.1` to

```
-l ###.###.220.3
```

Restart memcached with

```
service memcached restart
```

#### Securing Memcached

Memcached comes with no security features and can be connected to over
the internet by default. Anyone can run `telnet 128.151.220.3 11211` and
read cached data. To prevent this, add IP table rules denying access to
everyone but a select few IP address ([[Web1]],
[[Webplusplus]], etc).

Create `/etc/network/if-pre-up.d/memcache_firewall` with the following
contents. Add more acceptable IP addresses as necessary.

```
iptables -A INPUT -p tcp --dport 11211 -s 128.151.220.2 -j ACCEPT
iptables -A INPUT -p tcp --dport 11211 -s 128.151.220.186 -j ACCEPT
iptables -A INPUT -p tcp --dport 11211 -j DROP
```

Make it executable and run it with

```
chmod +x /etc/network/if-pre-up.d/memcache_firewall
. /etc/network/if-pre-up.d/memcache_firewall
```

Test that it\'s working by attempting to connect with
`telnet ###.###.220.3 11211` from an unapproved machine, such as a
personal computer or lab machine. You should only be able to connect
from approved machines, such as [[Web1]].

