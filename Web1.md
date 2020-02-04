# Info
* IP = `###.###.167.68`
* Purpose = Primary web server
* Kerberized logins = No
* AFS client = Yes
* Hardware (historic)
    * Model = HP ProLiant DL360 G7
    * Architecture = x86_64
    * Processor = 2.4GHz Intel Xeon E5620
    * Memory = 6GB Redundant
    * Storage = 4x 72GB 10K SAS HDDs in RAID 5
    * Disc Drives = DVD-ROM
    * Redundant Power = Yes
* Hardware (current)
    * VM (QEMU/KVM) on [[normandy]]
    * 4 cores
    * 4 GB RAM
* OS = Debian 8.7.1

Web1 is CIF's production Web server currently hosting our website at
<https://cif.rochester.edu>. It is running Debian 8.7.1. Development
work was supposed to be done on [[Webplusplus]],
but that server seems to have been taken offline.

Historically, Web1 hosted [[dlions]] and
[[wwwtest]] but no longer does.

In January of 2020, Web1 was migrated to our new VM servers. 

WordPress
---------

The majority of the CIF website is powered by the
[WordPress](http://wordpress.org) content management system because it
makes managing the website easy enough for even our least tech-savvy
members, is popular enough to be highly supported, and is customizable
to our needs.

### WordPress Plugins

The CIF WordPress theme has the following plugin dependencies. These
plugins can be downloaded from the WordPress admin area, or downloaded
manually and placed in `wp-content/plugins/`.

-   [Advanced Custom Fields](http://www.advancedcustomfields.com)
    -   [ACF: Flexible Content
        Field](http://www.advancedcustomfields.com/add-ons/flexible-content-field/)
    -   [ACF: Gallery
        Field](http://www.advancedcustomfields.com/add-ons/gallery-field/)
    -   [ACF: Repeater
        Field](http://www.advancedcustomfields.com/add-ons/repeater-field/)
-   [Google Calendar
    Events](http://rhanney.co.uk/plugins/google-calendar-events/)

The ACF plugins were paid for and donated by Nate Hart, and are
under a license in which they can not be redistributed. This means they
**must remain outside of version control** and **can not be downloaded
or moved from our servers.** Unfortunately, proprietary software is
something that must be dealt with at times.

#### Advanced Custom Fields Plugin

The Advanced Custom Fields plugin is used to customize the WordPress
editor to allow authors to have better control over design elements.

#### Simple Calendar Plugin

Simple Calendar is used to pull events from the CIF Google calendar.

#### WP-DBManager Plugin

It is highly recommended to use
[WP-DBManager](http://wordpress.org/plugins/wp-dbmanager/) for handling
automated database backups and maintenance.

#### Google XML Sitemaps Plugin

The [Google XML Sitemaps
plugin](http://www.arnebrachhold.de/projects/wordpress-plugins/google-xml-sitemaps-generator/)
can be installed to generate a site map for search engines to use.

#### EWWW Image Optimizer Plugin

The [EWWW Image Optimizer
plugin](http://wordpress.org/plugins/ewww-image-optimizer/) will
automatically optimize images when they are uploaded. This will reduce
file size and help our pages load faster.

Setup
-----

### OS Installation

Install Debian from the netinstall CD. During setup, make the following
selections:

For partitioning:

-   Select "Guided - use entire disk"
    -   Select the drive to use
    -   Select "All files in one partition"

For network setup:

-   Setup will try to configure the network with DHCP, but then will
    complain about not having a default route (unless that issue has
    been fixed by the time you try this). When it asks if you want to
    continue without a default route, select "No", then enter the
    proper static IP information.

For package manager setup:

-   When asked to choose a mirror, you may want to select the one at RIT
    (mirror.rit.edu) since it's so close by, but the default one will
    work too.

For software selection:

-   Select only OpenSSH Server and Standard System Utilities (we'll
    install the Web server later)

### OS Configuration

You'll probably want to go ahead and:

```
sudo -s
```

so that you'll become root and stay there, since you'll need that for
most of these operations.

Check your sources.list and make sure the contrib and non-free repos are
included.

```
nano /etc/apt/sources.list
```

It should read something like:

```
# deb cdrom:[Debian GNU/Linux 8.7.1 _Jessie_ - Official amd64 NETINST Binary-1 20170116-10:57]/ jessie main
#deb cdrom:[Debian GNU/Linux 8.7.1 _Jessie_ - Official amd64 NETINST Binary-1 20170116-10:57]/ jessie main
deb http://mirror.rit.edu/debian/ jessie main contrib non-free
deb-src http://mirror.rit.edu/debian/ jessie main contrib non-free
deb http://security.debian.org/ jessie/updates main contrib non-free
deb-src http://security.debian.org/ jessie/updates main contrib non-free
# jessie-updates, previously known as 'volatile'
deb http://mirror.rit.edu/debian/ jessie-updates main contrib non-free
deb-src http://mirror.rit.edu/debian/ jessie-updates main contrib non-free
```

Once you've double-checked that, update the package listings
(especially if you edited sources.list):

```
apt-get update
```

Git is necessary for pulling the site files from our GitHub repository.

```
apt-get install git
```

### Web Server Setup

The CIF website runs on WordPress, and panel uses LDAP to obtain
authenticated user data, so PHP with LDAP support and MySQL support are
required. Imagick support in PHP is required for WordPress to create
scaled versions of images and allow image editing. ssmtp is required for
sending mail from the server without using an external mail server. The
jpg/png/gif libraries are for image compression (useful for reducing
uploaded image file sizes so our pages load faster):

Now the packages can be installed.

```
apt-get install mysql-server apache2-mpm-worker libapache2-mod-fastcgi \
                      php5 php5-fpm php5-curl php5-mysql php5-ldap \
                      php5-imagick php5-gd php5-memcache ssmtp \
                      libjpeg-progs optipng gifsicle
```

NOTE: "php-ape" used to be on that list, but it seems not to exist in
the repos anymore, and no documentation could be found on just what it
was actually used for\...

While setting up the server, apache should be disabled.

```
service apache2 stop
```

Be sure to delete `/var/www/html/index.html` as we don't need it and it
will take precedence over `index.php` when setup is finished.

Edit `/etc/apache2/apache2.conf` and set `AllowOverride` to `All` under
the `<Directory /var/www/>` block.

#### Files You Will Need

Assuming this installation is not from scratch, you will need to copy
over the following files from a preexisting server. Be sure to change
the values in the files to be relevant to the server they will be on.

-   The CIF SSL certificate files, see [Enabling
    HTTPS](Enabling_HTTPS "wikilink") for a list
-   For media files, see
    [[Media]]
-   `/etc/ssl/certs/cifroot.pem`
-   `/etc/ssl/certs/weblogin.pem` (?)
-   `/etc/apache2/uidno` (?)
-   `/etc/apache2/uidmap` (?)
-   `/var/www/main/.htaccess`
-   `/var/www/main/wp-config.php`
-   `/var/www/cdn/wp-uploads/`
-   `/var/www/main/wp-content/` (the entire directory, excluding the
    `/var/www/main/wp-content/themes/cif/`)
-   `/var/www/panel/panel-config.php`
-   A WordPress database dump
    (`mysqldump -u wordpress -p wordpress > wordpress.sql`, you will
    need the `wordpress` MySQL user's password)

NOTE: Files marked with (?) were not found at the last rebuild and may
no longer be needed.

#### SSL VirtualHost

Follow the instructions for enabling HTTPS at [[Enabling
HTTPS]].
Place `cifroot.pem` in `/etc/ssl/certs/` (necessary for use with
Panel's `CifLDAP` class).

Configure server settings for the website by editing
`/etc/apache2/sites-available/default-ssl`:

-   Add `ServerName cif.rochester.edu` above the `ServerAdmin` line
-   Change `ServerAdmin webmaster@localhost` to
    `ServerAdmin techdirector@cif.rochester.edu`
-   Add
    `Redirect permanent /cdn `[`https://cdn.cif.rochester.edu/`](https://cdn.cif.rochester.edu/)
    under the `DocumentRoot` line

Prevent the outside world from poking around our `.git/` directories by
adding the following directive:

```
<Directory  ~ "\.git">
    Order allow,deny
    Deny from all
</Directory>
```

Add the following to deny access to our WordPress config:

```
<files wp-config.php>
    order allow,deny
    deny from all
</files>
```

Add the following lines to prevent some browsers from encountering 400
errors because of the size of the WebAuth cookies being transferred:

```
# Prevents browsers from receiving a 400 error when sending WebAuth cookies
LimitRequestFieldSize 12392
```

Add the following to enable gzip and caching:

```
# Enable gzip
AddOutputFilterByType DEFLATE text/plain
AddOutputFilterByType DEFLATE text/html
AddOutputFilterByType DEFLATE text/xml
AddOutputFilterByType DEFLATE text/css
AddOutputFilterByType DEFLATE application/xml
AddOutputFilterByType DEFLATE application/xhtml+xml
AddOutputFilterByType DEFLATE application/rss+xml
AddOutputFilterByType DEFLATE application/javascript
AddOutputFilterByType DEFLATE application/x-javascript

# Associate .js with text/javascript (if not present in /etc/mime.types)
AddType text/javascript .js

# Set expires headers for caching
ExpiresActive On
ExpiresDefault "access plus 1 seconds"
ExpiresByType image/x-icon "access plus 2692000 seconds"
ExpiresByType image/jpeg "access plus 2692000 seconds"
ExpiresByType image/png "access plus 2692000 seconds"
ExpiresByType image/gif "access plus 2692000 seconds"
ExpiresByType application/x-shockwave-flash "access plus 2692000 seconds"
ExpiresByType text/css "access plus 2692000 seconds"
ExpiresByType text/javascript "access plus 2692000 seconds"
ExpiresByType application/x-javascript "access plus 2692000 seconds"
ExpiresByType text/html "access plus 600 seconds"
ExpiresByType application/xhtml+xml "access plus 600 seconds"

Header set Cache-Control "max-age=2692000, public"
Header set Cache-Control "max-age=600, private, must-revalidate"

Header unset ETag
Header unset Last-Modified
```

Enable this SSL configuration and enable the headers module with

```
a2enmod expires
a2ensite default-ssl
```

#### Panel VirtualHost

Create `/etc/apache2/sites-available/panel.conf` with the following
contents:

```
# Leave commented unless we have a cert which covers panel.cif.rochester.edu 
#<VirtualHost 128.151.220.5:443 [2001:470:1f07:fc3:c1f:8097:dc05:1]:443>
    <Location /panel>
	    AuthType WebAuth
	    require valid-user

	    # LDAP attributes to obtain
	    # employeeNumber is LCC
	    WebAuthLdapAttribute displayName
	    WebAuthLdapAttribute givenName
	    WebAuthLdapAttribute mail
	    WebAuthLdapAttribute uid
	    WebAuthLdapAttribute employeeNumber
	    WebAuthLdapAttribute loginShell
	    WebAuthLdapAttribute memberOf

	    WebAuthPostReturnURL /panel/

	    WebAuthUseCreds on
	    WebAuthCred krb5 krbtgt/cif.rochester.edu@CIF.ROCHESTER.EDU
	    WebAuthCred krb5 afs/cif.rochester.edu@CIF.ROCHESTER.EDU
	    WebAuthCred krb5 ldap/labmistress.cif.rochester.edu@CIF.ROCHESTER.EDU
    </Location>

    Alias /panel /var/www/panel
    <Directory /var/www/panel>
	    Options +FollowSymLinks -MultiViews

	    # Don't look for .htaccess files, etc.
	    AllowOverride None
	    Order allow,deny
	    allow from all
	    
	    RewriteEngine on
	    RewriteBase /panel/

	    # Redirect our legacy /adduser.php page to /join
	    RewriteRule ^adduser.php$ join [R=301,L]

	    # Remove the trailing slash unless this is a directory
	    # Don't redirect POST requests to preserve POST data
	    RewriteCond %{REQUEST_METHOD} !POST
	    RewriteCond %{REQUEST_FILENAME} !-d
	    RewriteRule ^(.*)/$ $1 [R=301,L]

	    # Rewrite PHP files to an extensionless URL
	    RewriteCond %{REQUEST_FILENAME} !-d
	    RewriteCond %{REQUEST_FILENAME}\.php -f
	    RewriteRule ^(.*)$ $1.php [L]

	    # Redirect external PHP requests to the extensionless url
	    # Don't redirect POST requests to preserve POST data
	    RewriteCond %{REQUEST_METHOD} !POST
	    RewriteCond %{THE_REQUEST} ^[A-Z]+\ /([^/]+/)*[^.#?\ ]+\.php([#?][^\ ]*)?\ HTTP/
	    RewriteRule ^(([^/]+/)*[^.]+)\.php $1 [R=301,L]
    </Directory>

    # Deny access to Panel's config file
    <Files panel-config.php>
	    order allow,deny
	    deny from all
    </Files>

    # Regex matches /panel/logout.php and /panel/logout
    <Location ~ "/panel/logout(.php|)">
	    WebAuthDoLogout on
	    WebAuthReturnURL https://webplusplus.cif.rochester.edu/panel/
    </Location>

    # Regex matches /panel/join.php and /panel/join
    <Location ~ "/panel/join(.php|)">
	    # Allow this page to be viewed without authentification
	    Satisfy any
	    Allow from all
	    Order deny,allow

	    SetEnv LDAPTLS_CACERTDIR /etc/ssl/certs
    </Location>

    # Regex matches /panel/adduser.php and /panel/adduser
    <Location ~ "/panel/adduser(.php|)">
	    # Allow this page to be viewed without authentification
	    Satisfy any
	    Allow from all
	    Order deny,allow

	    SetEnv LDAPTLS_CACERTDIR /etc/ssl/certs
    </Location>

    <Location /panel/public/>
	    # Allow files in this subdirectory to be viewed without authentification
	    Satisfy Any
	    Allow from all
	    Order deny,allow
    </Location>
#</VirtualHost>
```

Enable this virtual host with `a2ensite panel`

Some parts of panel, such as password changes, are logged to
`/var/log/account-creation/`. Create this directory and give the web
server permission to write to it.

```
mkdir /var/log/account-creation
chown www-data /var/log/account-creation
```

#### CDN VirtualHost

Create `/etc/apache2/sites-available/cdn.conf` with the following
contents:

```
<VirtualHost *:80>
    <VirtualHost *:80>
    ServerName cdn.cif.rochester.edu
    DocumentRoot /var/www/cdn
    Redirect permanent / https://cdn.cif.rochester.edu/
</VirtualHost>

<VirtualHost *:443>
    ServerName cdn.cif.rochester.edu
    ServerAdmin techdirector@cif.rochester.edu

    # Enable cross-origin resource sharing
    Header set Access-Control-Allow-Origin "*"

    DocumentRoot /var/www/cdn
    <Directory />
	    Options FollowSymLinks
	    AllowOverride None
    </Directory>
    <Directory /var/www/cdn>
	    Options Indexes FollowSymLinks
	    AllowOverride None
	    Order allow,deny
	    allow from all
    </Directory>

    # Enable gzip
    AddOutputFilterByType DEFLATE text/plain
    AddOutputFilterByType DEFLATE text/html
    AddOutputFilterByType DEFLATE text/xml
    AddOutputFilterByType DEFLATE text/css
    AddOutputFilterByType DEFLATE application/xml
    AddOutputFilterByType DEFLATE application/xhtml+xml
    AddOutputFilterByType DEFLATE application/rss+xml
    AddOutputFilterByType DEFLATE application/javascript
    AddOutputFilterByType DEFLATE application/x-javascript

    # Associate .js with text/javascript (if not present in /etc/mime.types)
    AddType text/javascript .js

    # Set expires headers for caching
    ExpiresActive On
    ExpiresDefault "access plus 1 seconds"
    ExpiresByType image/x-icon "access plus 2692000 seconds"
    ExpiresByType image/jpeg "access plus 2692000 seconds"
    ExpiresByType image/png "access plus 2692000 seconds"
    ExpiresByType image/gif "access plus 2692000 seconds"
    ExpiresByType application/x-shockwave-flash "access plus 2692000 seconds"
    ExpiresByType text/css "access plus 2692000 seconds"
    ExpiresByType text/javascript "access plus 2692000 seconds"
    ExpiresByType application/x-javascript "access plus 2692000 seconds"
    ExpiresByType text/html "access plus 600 seconds"
    ExpiresByType application/xhtml+xml "access plus 600 seconds"

    Header set Cache-Control "max-age=2692000, public"
    Header set Cache-Control "max-age=600, private, must-revalidate"

    Header unset ETag
    Header unset Last-Modified

    ErrorLog ${APACHE_LOG_DIR}/cdn_error.log
    # Possible values include: debug, info, notice, warn, error, crit,        # alert, emerg.
    LogLevel warn
    CustomLog ${APACHE_LOG_DIR}/cdn_ssl_access.log combined

    #   SSL Engine Switch:
    #   Enable/Disable SSL for this virtual host.
    SSLEngine on

    #   A self-signed (snakeoil) certificate can be created by installing
    #   the ssl-cert package. See
    #   /usr/share/doc/apache2.2-common/README.Debian.gz for more info.
    #   If both key and certificate are stored in the same file, only the
    #   SSLCertificateFile directive is needed.
    SSLCertificateFile    /etc/ssl/certs/__cif_rochester_edu_cert.cer
    SSLCertificateKeyFile /etc/ssl/private/private_key.pem

    #   Server Certificate Chain:
    #   Point SSLCertificateChainFile at a file containing the
    #   concatenation of PEM encoded CA certificates which form the
    #   certificate chain for the server certificate. Alternatively
    #   the referenced file can be the same as SSLCertificateFile
    #   when the CA certificates are directly appended to the server
    #   certificate for convinience.
    #SSLCertificateChainFile /etc/apache2/ssl.crt/server-ca.crt
    SSLCertificateChainFile /etc/apache2/ssl.crt/__cif_rochester_edu_interm.cer
    
    #   Certificate Authority (CA):
    #   Set the CA certificate verification path where to find CA
    #   certificates for client authentication or alternatively one
    #   huge file containing all of them (file must be PEM encoded)
    #   Note: Inside SSLCACertificatePath you need hash symlinks
    #         to point to the certificate files. Use the provided
    #         Makefile to update the hash symlinks after changes.
    #SSLCACertificatePath /etc/ssl/certs/
    #SSLCACertificateFile /etc/apache2/ssl.crt/ca-bundle.crt

    #   Certificate Revocation Lists (CRL):
    #   Set the CA revocation path where to find CA CRLs for client
    #   authentication or alternatively one huge file containing all
    #   of them (file must be PEM encoded)
    #   Note: Inside SSLCARevocationPath you need hash symlinks
    #         to point to the certificate files. Use the provided
    #         Makefile to update the hash symlinks after changes.
    #SSLCARevocationPath /etc/apache2/ssl.crl/
    #SSLCARevocationFile /etc/apache2/ssl.crl/ca-bundle.crl

    #   Client Authentication (Type):
    #   Client certificate verification type and depth.  Types are
    #   none, optional, require and optional_no_ca.  Depth is a
    #   number which specifies how deeply to verify the certificate
    #   issuer chain before deciding the certificate is not valid.
    #SSLVerifyClient require
    #SSLVerifyDepth  10

    #   Access Control:
    #   With SSLRequire you can do per-directory access control based
    #   on arbitrary complex boolean expressions containing server
    #   variable checks and other lookup directives.  The syntax is a
    #   mixture between C and Perl.  See the mod_ssl documentation
    #   for more details.
    #<Location />
    #SSLRequire (    %{SSL_CIPHER} !~ m/^(EXP|NULL)/ \
    #            and %{SSL_CLIENT_S_DN_O} eq "Snake Oil, Ltd." \
    #            and %{SSL_CLIENT_S_DN_OU} in {"Staff", "CA", "Dev"} \
    #            and %{TIME_WDAY} >= 1 and %{TIME_WDAY} <= 5 \
    #            and %{TIME_HOUR} >= 8 and %{TIME_HOUR} <= 20       ) \
    #           or %{REMOTE_ADDR} =~ m/^192\.76\.162\.[0-9]+$/
    #</Location>

    #   SSL Engine Options:
    #   Set various options for the SSL engine.
    #   o FakeBasicAuth:
    #     Translate the client X.509 into a Basic Authorisation.  This means that
    #     the standard Auth/DBMAuth methods can be used for access control.  The
    #     user name is the `one line' version of the client's X.509 certificate.
    #     Note that no password is obtained from the user. Every entry in the user
    #     file needs this password: `xxj31ZMTZzkVA'.
    #   o ExportCertData:
    #     This exports two additional environment variables: SSL_CLIENT_CERT and
    #     SSL_SERVER_CERT. These contain the PEM-encoded certificates of the
    #     server (always existing) and the client (only existing when client
    #     authentication is used). This can be used to import the certificates
    #     into CGI scripts.
    #   o StdEnvVars:
    #     This exports the standard SSL/TLS related `SSL_*' environment variables.
    #     Per default this exportation is switched off for performance reasons,
    #     because the extraction step is an expensive operation and is usually
    #     useless for serving static content. So one usually enables the
    #     exportation for CGI and SSI requests only.
    #   o StrictRequire:
    #     This denies access when "SSLRequireSSL" or "SSLRequire" applied even
    #     under a "Satisfy any" situation, i.e. when it applies access is denied
    #     and no other module can change it.
    #   o OptRenegotiate:
    #     This enables optimized SSL connection renegotiation handling when SSL
    #     directives are used in per-directory context.
    #SSLOptions +FakeBasicAuth +ExportCertData +StrictRequire
    <FilesMatch "\.(cgi|shtml|phtml|php)$">
	    SSLOptions +StdEnvVars
    </FilesMatch>
    <Directory /usr/lib/cgi-bin>
	    SSLOptions +StdEnvVars
    </Directory>

    #   SSL Protocol Adjustments:
    #   The safe and default but still SSL/TLS standard compliant shutdown
    #   approach is that mod_ssl sends the close notify alert but doesn't wait for
    #   the close notify alert from client. When you need a different shutdown
    #   approach you can use one of the following variables:
    #   o ssl-unclean-shutdown:
    #     This forces an unclean shutdown when the connection is closed, i.e. no
    #     SSL close notify alert is send or allowed to received.  This violates
    #     the SSL/TLS standard but is needed for some brain-dead browsers. Use
    #     this when you receive I/O errors because of the standard approach where
    #     mod_ssl sends the close notify alert.
    #   o ssl-accurate-shutdown:
    #     This forces an accurate shutdown when the connection is closed, i.e. a
    #     SSL close notify alert is send and mod_ssl waits for the close notify
    #     alert of the client. This is 100% SSL/TLS standard compliant, but in
    #     practice often causes hanging connections with brain-dead browsers. Use
    #     this only for browsers where you know that their SSL implementation
    #     works correctly.
    #   Notice: Most problems of broken clients are also related to the HTTP
    #   keep-alive facility, so you usually additionally want to disable
    #   keep-alive for those clients, too. Use variable "nokeepalive" for this.
    #   Similarly, one has to force some clients to use HTTP/1.0 to workaround
    #   their broken HTTP/1.1 implementation. Use variables "downgrade-1.0" and
    #   "force-response-1.0" for this.
    BrowserMatch "MSIE [2-6]" \
	    nokeepalive ssl-unclean-shutdown \
	    downgrade-1.0 force-response-1.0
    # MSIE 7 and newer should be able to use keepalive
    BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown
</VirtualHost>
```

Then enable the Apache headers module:

```
a2enmod headers
```

Import the CDN VirtualHost into the default-ssl one to place it after
our default host, so that by default requests will go to the default-ssl
VirtualHost. Append this to the end of
`/etc/apache2/sites-available/default-ssl.conf`:

```
Include sites-available/cdn.conf
```

To allow these virtual hosts to work together, add the following under
the <IfModule ssl_module> block in `/etc/apache2/ports.conf`:

```
NameVirtualHost *:443
```

#### php.ini

Edit `/etc/php5/fpm/php.ini`

-   Set `display_errors = On`
-   Set `display_startup_errors = On` for
    [[Webplusplus]] and to `Off` for Web1.
-   Set `upload_max_filesize = 10M`
    -   This is because we occasionally upload full-sized photos. Scaled
        down versions are served to visitors, but it's good to have the
        original size.
-   Uncomment `cgi.fix_pathinfo` and set it to `0`
-   Change `;sendmail_path =` to
    `sendmail_path = /usr/sbin/sendmail -t -i`
-   Change `;date.timezone =` to `date.timezone = America/New_York`

#### php5-fpm

Run the following to create `/usr/lib/cgi-bin/php5.fcgi` for the web
server.

```
sudo touch /usr/lib/cgi-bin/php5.fcgi
sudo chown -R www-data:www-data /usr/lib/cgi-bin
```

Create `/etc/apache2/conf-available/php5-fpm.conf` with the following
contents to pass PHP requests to FastCGI.

```
<IfModule mod_fastcgi.c>
    AddHandler php5.fcgi .php
    Action php5.fcgi /php5.fcgi
    Alias /php5.fcgi /usr/lib/cgi-bin/php5.fcgi
    FastCgiExternalServer /usr/lib/cgi-bin/php5.fcgi -socket /var/run/php5-fpm.sock -pass-header Authorization 

    # NOTE: using '/usr/lib/cgi-bin/php5-cgi' here does not work, 
    #   it doesn't exist in the filesystem!
    <Directory /usr/lib/cgi-bin>
        Require all granted
    </Directory>
</Ifmodule>
```

Enable this config with

```
a2enconf php5-fpm.conf
```

#### ssmtp.conf

Edit `/etc/ssmtp/ssmtp.conf`

-   Uncomment `#FromLineOverride=YES` to allow the `From` header to be
    overwritten.
-   Ensure that `hostname` contains the full `.cif.rochester.edu`
    portion of the hostname.

#### ldap.conf

Edit `/etc/ldap/ldap.conf`

-   Add `TLS_REQCERT allow`, which is required to get around TLS issues
    when connecting securely to the University's LDAP

This is problematic because it allows for man-in-the-middle attacks, but
there is no way to avoid setting this system-wide without breaking CIF
account creation.

#### Database Setup

A database for WordPress will be required. For security purposes, a
`wordpress` MySQL user should be created for WordPress to use rather
than using the `root` user. Create the database and the user by running
the following after entering the database console as root with
`mysql -u root -p`

```
CREATE DATABASE wordpress;
GRANT ALL ON wordpress.* TO 'wordpress'@'localhost' IDENTIFIED BY '<wordpress user's password>';
```

#### WebAuth Setup

Set up WebAuth according to the instructions at
[[WebAuth]].

The following steps have probably already been taken care of for you,
but they're here for reference:

The `web1-webauth` user in Active Directory will need addition
permissions to create new users and modify their account information.

For permission to manage users, open Active Directory Users and
Computers, right click People (For [[web++]], right
click on Testing instead) under CIF.ROCHESTER.EDU and select Delegation
Control. Add the `web1-webauth` user and check the following boxes:

-   Create, delete, and manage users
-   Create, delete, and manage groups
-   Modify the membership of a group
-   Create, delete, and manage inetOrgPersons
-   Reset inetOrgPersons passwords
-   Read inetOrgPersons information

Also right click Users under CIF.ROCHESTER.EDU and select Delegation
Control. Add the `web1-webauth` user and check the following boxes:

-   Create, delete, and manage groups
-   Modify the membership of a group

Finally, right click YearGroups under People and select Delegation
Control. Add the `web1-webauth` user and check the following boxes:

-   Create, delete, and manage groups
-   Modify the membership of a group

For users to be able to change their Active Directory properties
(changing their LCC, password, etc.), they will need the appropriate
permissions. Open Active Directory Users and Computers on
[[Labmaster]] and select View → Advanced Features
from the menu bar. Then right click on People (probably under
cif.rochester.edu in the sidebar, click Testing for
[[web++]]) and select Properties, then select the
Security tab. Click Advanced to open the Advanced Security Settings
window. Click Add, click "Select a principle" and enter SELF and then
click OK. Ensure that "Write all properties" is checked and that these
permissions apply to "This object and all descendant objects." Users
should now be able to write all of their own properties aside from
"Account supports Kerberos AES-\*-Bit encryption" and "Member of."
From the Advanced Security Settings window, select Add again and enter
SELF as the principle name. Set "Applies to" to "Descendant
InetOrgPerson objects" and ensure that "Reset password" and "Change
password" is checked.

You should enable permissions inheritance for all people by running the
following from an administrative Powershell:

```
$users = Get-ADUser -ldapfilter “(objectclass=user)” -searchbase “ou=People,dc=cif,dc=rochester,dc=edu”
ForEach($user in $users)
{
    # Binding the users to DS
    $ou = [ADSI](“LDAP://” + $user)
    $sec = $ou.psbase.objectSecurity

    if ($sec.get_AreAccessRulesProtected())
    {
        $isProtected = $false ## allows inheritance
        $preserveInheritance = $true ## preserver inhreited rules
        $sec.SetAccessRuleProtection($isProtected, $preserveInheritance)
        $ou.psbase.commitchanges()
        Write-Host “$user is now inherting permissions”;
    }
    else
    {
        Write-Host “$User Inheritable Permission already set”
    }
}
```

### Website Setup

First, set the SGID bit of `/var/www/` with the following:

```
sudo chmod g+s /var/www/
sudo find /var/www/ -type d -exec chmod g+s '{}' +
```

This will make it so that any files created in `/var/www/` will be owned
by the group which owns `/var/www/`, which is the web server group. This
way, any files created by a user in that directory will be accessible by
the web server, avoiding permissions issues.

First, copy the production website down from GitHub.

```
cd /var/www/
git clone https://github.com/CIF-Rochester/Website.git main
cd main/
```

#### WordPress

Before installing WordPress, you'll need a copy of `wp-config.php` and
the entire `wp-content/` directory from the CIF website, as well as a
dump of the WordPress database
(`mysqldump -u wordpress -p wordpress > wordpress.sql`, you will need
the `wordpress` MySQL user's password). You should also copy over an
existing `.htaccess` The web server should also have `mod_rewrite`
enabled to allow "pretty permalinks." Enable the module.

```
a2enmod rewrite
```

Run the following to install the latest WordPress version:

```
cd /var/www/main
curl -L -O http://wordpress.org/latest.tar.gz
tar zxvf latest.tar.gz && mv wordpress/* . && rmdir wordpress && rm latest.tar.gz
```

Now copy over the backups of `wp-config.php` and `wp-content/`, removing
the `wp-content/themes/cif/` directory before you do so. Copy
`wp-uploads` to `/var/www/cdn/`

If you did not copy over an existing `.htaccess`, create an empty one.

```
touch .htaccess
```

Ensure that the following is in
`/etc/apache2/sites-available/default-ssl.conf`:

```
<files wp-config.php>
    order allow,deny
    deny from all
</files>
```

Add the following to `/etc/apache2/site-available/default-ssl`:

```
<Directory /var/www/main/>
    # Block the include-only WordPress files
    RewriteEngine On
    RewriteBase /
    RewriteRule ^wp-admin/includes/ - [F,L]
    RewriteRule !^wp-includes/ - [S=3]
    RewriteRule ^wp-includes/[^/]+\.php$ - [F,L]
    RewriteRule ^wp-includes/js/tinymce/langs/.+\.php - [F,L]
    RewriteRule ^wp-includes/theme-compat/ - [F,L]
</Directory>
```

Now permissions should be adjusted so that WordPress can upload media
files and update core/plugin files without asking for FTP credentials
and normal users in the `www-data` group can modify web files without
sudo permissions.

```
chown -R www-data:www-data /var/www/
chmod -R g+rw /var/www
# The following lines might not be necessary
#chmod g+rwx /var/www/wp-content
#chmod g+rwx /var/www/.htaccess
```

Edit `wp-config.php` and add the following above the
`/* That's all, stop editing! Happy blogging. */` line: (shouldn't need
to be done if you copied the file from the old server like we told you
to!)

```
// Use the CIF theme by default
define('WP_DEFAULT_THEME', 'cif');

// Should be cdn-webplusplus.cif.rochester on web++
define(UPLOAD_URL_PATH, 'https://cdn.cif.rochester.edu/wp-uploads');
define(UPLOADS, '/var/www/cdn/wp-uploads');

// Increase the memory allocated to WordPress
define('WP_MEMORY_LIMIT', '64M');

define('WP_CACHE_KEY_SALT', 'web1_');
$memcached_servers = array(
    'default' => array(
        '128.151.220.3:11211',
    )
);
```

The permissions on `wp-config.php` should be set to 660.

```
chmod 660 /var/www/main/wp-config.php
```

The WordPress database backup should now be imported.

```
mysql -u wordpress -p wordpress < wordpress.sql
```

The CIF WordPress theme uses its own config file to allow production and
development to set their own values without changing configurations in
the repository. Copy the `theme-config-sample.php` from the repository
(or copy over a preexisting `theme-config.php`) and set the variables to
the correct values for the server that WordPress is on.

#### CDN

Clone the production version of our CDN down from GitHub.

```
cd /var/www/
git clone https://github.com/CIF-Rochester/CDN.git cdn
cd cdn/
```

The CDN hosts our stylesheets and other assets shared by all of our
online properties.

#### Panel

First, copy the production version of Panel down from GitHub.

```
cd /var/www/
git clone https://github.com/CIF-Rochester/Panel.git panel
cd panel/
```

Panel uses its own config file for portability. Copy the
`panel-config-sample.php` from the repository (or copy over a
preexisting `panel-config.php`) to `panel-config.php` and set the
variables to the correct values for the server that panel is on. The
permissions on `panel-config.php` should be 660.

```
chmod 660 /var/www/panel/panel-config.php
```

Panel uses Twig for rendering templates, which can use a cache directory
to cache templates. Create that directory with

```
mkdir /var/cache/twig/
chgrp www-data /var/cache/twig/
chmod 775 /var/cache/twig/
```

Install the latest tarball of Twig from
<https://github.com/fabpot/Twig/tags>. The installation process should
be similar to this:

```
cd /var/www/panel
wget https://github.com/fabpot/Twig/archive/v1.16.2.tar.gz
tar xzf v1.16.2.tar.gz
rm v1.16.2.tar.gz
```

##### AFS

First, install the AFS client libraries and support for using Kerberos
with AFS.

```
apt-get install openafs-client openafs-krb5
```

When configuring AFS, use the following settings:

-   AFS cell: `cif.rochester.edu`
-   Cache size: `3705000`

Create a disk image for AFS cache:

```
cd /var/cache
dd if=/dev/zero of=openafs.img bs=10M count=410   # (~4.1 GB partition)
mkfs.ext4 -F openafs.img
sh -c "echo '/var/cache/openafs.img /var/cache/openafs ext4 defaults,loop 0 2' >> /etc/fstab"
tune2fs -c 0 -i 0 -m 0 openafs.img
mount /var/cache/openafs
```

Edit `/etc/openafs/CellServDB` and prepend the following to the top of
the file. This is necessary for Panel to interface with the AFS server.

```
>cif.rochester.edu
128.151.220.11                  #blackhole.cif.rochester.edu
```

#### Media

Set up CIF's member media site as per
[[Media]].

### Finishing Touches

Apache can now be started with `service apache2 start`

NOTE: If you get errors about non-existent commands (Action,
WebAuthOptional, etc.), you may need to install additional modules. When
setting up on the HP DL360 G7 with Debian 8.7.1, we had to do:

```
apt-get install libapache2-mod-actions libapache2-mod-webauth libapache2-mod-webauthldap
a2enmod actions
a2enmod webauth
a2enmod webauthldap
```

Then try starting Apache; it should work now.

Now that WordPress has been installed and configured, some settings may
need to be regenerated or reset. From the WordPress admin area, go to
Setting → Permalinks and just click "Save Changes" to regenerate
permalink rules (these are rewrite rules in the `.htaccess` file). Also
visit `cif.rochester.edu/wp-admin/options.php` and ensure that
`image_default_link_type` is set to `none`.

If the events calendar is not updating correctly, go to Settings →
Google Calendar Events and click Refresh on the CIF Events feed. This
will reset the events cache.
