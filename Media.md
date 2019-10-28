Setup
-----

### Install PHPUnit

PHPUnit is used for unit tests to ensure that the site functions as
expected and that future changes to the codebase do not break existing
functionality. Install it with

```
apt-get install phpunit
```

### Clone the Repository

Clone the site files from GitHub.

```
cd /var/www/
git clone https://github.com/CIF-Rochester/Media.git cif-media
cd cif-media/
```

### Copying Over Existing Files

If the media website is being moved, you will need to copy over the
following files from the previous installation to the new server:

-   `/var/www/cif-media/cif-media-config.php`
-   `/var/www/cif-media/uploads/`

### Database Setup

A database for tracking media files will be required. For security
purposes, a `cif-media` MySQL user should be created rather than using
the `root` user. Create the database and the user by running the
following after entering the database console as root with
`mysql -u root -p`

```
CREATE DATABASE cif_media;
GRANT ALL ON cif_media.* TO 'cif-media'@'localhost' IDENTIFIED BY '<cif-media user's password>';
```

Now create the initial tables.

```
use cif_media;

CREATE TABLE images (
    id INT NOT NULL AUTO_INCREMENT,
    title VARCHAR(255),
    description TEXT,
    filename VARCHAR(255),
    type VARCHAR(32),
    uploader VARCHAR(16),
    uploaded DATE,
    histograms TEXT,
    primary key (id)
);

CREATE TABLE revisions (
    id INT NOT NULL AUTO_INCREMENT,
    image_id INT,
    filename VARCHAR(255),
    type VARCHAR(32),
    uploader VARCHAR(16),
    uploaded DATE,
    primary key (id)
);

CREATE TABLE tags (
    id INT NOT NULL AUTO_INCREMENT,
    name VARCHAR(255),
    primary key (id)
);

CREATE TABLE tag_relations (
    tag_id INT,
    image_id INT
);
```

You can confirm this succeeded with `show tables;` and
`show columns from images;`.

### Templating Setup

You can either install Twig into `/var/www/cif-media/`, or use the
version installed on Panel.

To use Panel\'s Twig copy (less space, and updates to that version will
affect this site as well):

```
ln -s /var/www/panel/Twig-1.16.2/ /var/www/cif-media/Twig
```

To install the latest tarball of Twig, the process should be similar to
this:

```
wget https://github.com/fabpot/Twig/archive/v1.16.2.tar.gz
tar xzf v1.16.2.tar.gz
rm v1.16.2.tar.gz
```

If a cache directory does not already exists, create one:

```
mkdir /var/cache/twig/
chgrp www-data /var/cache/twig/
chmod 775 /var/cache/twig/
```

### VirtualHost

Add the following line inside the `<VirtualHost _default_:443>` block in
`/etc/apache2/sites-available/default-ssl.conf` to redirect the
directory to the subdomain.

```
Redirect permanent /cif-media https://media.cif.rochester.edu/
```

Create `/etc/apache2/sites-available/media.conf` with the following
contents. The [mod_rewrite cheat
sheet](http://mod-rewrite-cheatsheet.com) might be useful here.

```
<VirtualHost *:80>
    ServerName media.cif.rochester.edu
    DocumentRoot /var/www/cif-media
    Redirect permanent / https://media.cif.rochester.edu/
</VirtualHost>

<VirtualHost *:443>
    ServerName media.cif.rochester.edu
    ServerAdmin techdirector@cif.rochester.edu

    DocumentRoot /var/www/cif-media
    <Directory />
        Options FollowSymLinks
        AllowOverride None
    </Directory>
    <Directory /var/www/cif-media>
        Options Indexes FollowSymLinks
        AllowOverride None
        Order allow,deny
        allow from all

        # Allow unauthenticated users to view pages
        # This will make WebAuth values available on all pages for logged in users
        AuthType WebAuth
        require valid-user
        WebAuthOptional on

        # LDAP attributes to obtain
        WebAuthLdapAttribute displayName
        WebAuthLdapAttribute givenName
        WebAuthLdapAttribute mail
        WebAuthLdapAttribute uid
        WebAuthLdapAttribute memberOf

        WebAuthPostReturnURL https://media.cif.rochester.edu

        WebAuthUseCreds on
        WebAuthCred krb5 krbtgt/cif.rochester.edu@CIF.ROCHESTER.EDU
        WebAuthCred krb5 afs/cif.rochester.edu@CIF.ROCHESTER.EDU
        WebAuthCred krb5 ldap/labmistress.cif.rochester.edu@CIF.ROCHESTER.EDU
        
        RewriteEngine on
        RewriteBase /

        # Allow /view/## to be synonymous with /view?id=##
        RewriteRule ^view/(\d+) view.php?id=$1 [L]

        # Allow /revisions/## to be synonymous with /revisions?id=##
        RewriteRule ^revisions/(\d+) revisions.php?id=$1 [L]

        # Allow /download/## to be synonymous with /download?id=##
        RewriteRule ^download/(\d+) download.php?id=$1 [L]

        # Allow /search/query to be synonymous with /search?for=query
        RewriteRule ^search/([^/]+) search.php?for=$1 [L]

        # Redirect /search?for=query to /search/query
        # Rewrite using %{THE_REQUEST} instead of %{QUERY_STRING} to prevent recursion
        RewriteCond %{THE_REQUEST} ^[A-Z]{3,9}\ /search\?for=([^\&\ ]+)
        RewriteRule ^search search/%1? [L,R=301]

        # Allow /tagged/tagname to be synonymous with /tagged?tag=tagname
        RewriteRule ^tagged/([^/]+) tagged.php?tag=$1 [L]

        # Allow /####/Month to be synonymous with /archive?year=####&month=Month
        RewriteRule ^(\d{4})/([^/]+) archive.php?year=$1&month=$2 [L]

        # Allow /revise/## to be synonymous with /revise?id=##
        RewriteRule ^members/revise/(\d+) members/revise.php?id=$1 [L]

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

    <Directory /var/www/cif-media/members>
        # Restrict access to this directory
        WebAuthOptional off
        require privgroup CN=admins,OU=LinuxGroups,OU=People,DC=cif,DC=rochester,DC=edu
        require privgroup CN=board,OU=LinuxGroups,OU=People,DC=cif,DC=rochester,DC=edu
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

    # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
    # error, crit, alert, emerg.
    # It is also possible to configure the loglevel for particular
    # modules, e.g.
    #LogLevel info ssl:warn

    ErrorLog ${APACHE_LOG_DIR}/media_error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

    # For most configuration files from conf-available/, which are
    # enabled or disabled at a global level, it is possible to
    # include a line for only one particular virtual host. For example the
    # following line enables the CGI configuration for this host only
    # after it has been globally disabled with "a2disconf".
    #Include conf-available/serve-cgi-bin.conf

    #   SSL Engine Switch:
    #   Enable/Disable SSL for this virtual host.
    SSLEngine on

    #   A self-signed (snakeoil) certificate can be created by installing
    #   the ssl-cert package. See
    #   /usr/share/doc/apache2/README.Debian.gz for more info.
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

    #   Certificate Authority (CA):
    #   Set the CA certificate verification path where to find CA
    #   certificates for client authentication or alternatively one
    #   huge file containing all of them (file must be PEM encoded)
    #   Note: Inside SSLCACertificatePath you need hash symlinks
    #        to point to the certificate files. Use the provided
    #        Makefile to update the hash symlinks after changes.
    #SSLCACertificatePath /etc/ssl/certs/
    #SSLCACertificateFile /etc/apache2/ssl.crt/ca-bundle.crt

    #   Certificate Revocation Lists (CRL):
    #   Set the CA revocation path where to find CA CRLs for client
    #   authentication or alternatively one huge file containing all
    #   of them (file must be PEM encoded)
    #   Note: Inside SSLCARevocationPath you need hash symlinks
    #        to point to the certificate files. Use the provided
    #        Makefile to update the hash symlinks after changes.
    #SSLCARevocationPath /etc/apache2/ssl.crl/
    #SSLCARevocationFile /etc/apache2/ssl.crl/ca-bundle.crl

    #   Client Authentication (Type):
    #   Client certificate verification type and depth.  Types are
    #   none, optional, require and optional_no_ca.  Depth is a
    #   number which specifies how deeply to verify the certificate
    #   issuer chain before deciding the certificate is not valid.
    #SSLVerifyClient require
    #SSLVerifyDepth  10

    #   SSL Engine Options:
    #   Set various options for the SSL engine.
    #   o FakeBasicAuth:
    #    Translate the client X.509 into a Basic Authorisation.  This means that
    #    the standard Auth/DBMAuth methods can be used for access control.  The
    #    user name is the `one line' version of the client's X.509 certificate.
    #    Note that no password is obtained from the user. Every entry in the user
    #    file needs this password: `xxj31ZMTZzkVA'.
    #   o ExportCertData:
    #    This exports two additional environment variables: SSL_CLIENT_CERT and
    #    SSL_SERVER_CERT. These contain the PEM-encoded certificates of the
    #    server (always existing) and the client (only existing when client
    #    authentication is used). This can be used to import the certificates
    #    into CGI scripts.
    #   o StdEnvVars:
    #    This exports the standard SSL/TLS related `SSL_*' environment variables.
    #    Per default this exportation is switched off for performance reasons,
    #    because the extraction step is an expensive operation and is usually
    #    useless for serving static content. So one usually enables the
    #    exportation for CGI and SSI requests only.
    #   o OptRenegotiate:
    #    This enables optimized SSL connection renegotiation handling when SSL
    #    directives are used in per-directory context.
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
    #    This forces an unclean shutdown when the connection is closed, i.e. no
    #    SSL close notify alert is send or allowed to received.  This violates
    #    the SSL/TLS standard but is needed for some brain-dead browsers. Use
    #    this when you receive I/O errors because of the standard approach where
    #    mod_ssl sends the close notify alert.
    #   o ssl-accurate-shutdown:
    #    This forces an accurate shutdown when the connection is closed, i.e. a
    #    SSL close notify alert is send and mod_ssl waits for the close notify
    #    alert of the client. This is 100% SSL/TLS standard compliant, but in
    #    practice often causes hanging connections with brain-dead browsers. Use
    #    this only for browsers where you know that their SSL implementation
    #    works correctly.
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

Import the media VirtualHost into the default-ssl one to place it after
our default host, so that by default requests will go to the default-ssl
VirtualHost. Append this to the end of
`/etc/apache2/sites-available/default-ssl.conf`:

```
Include sites-available/media.conf
```

Restart Apache for the change to take effect.

```
service apache2 restart
```

