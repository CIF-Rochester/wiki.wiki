Data is a VM on [[Sunstorm]] that was set up to be
the CIF mail server, as well as several other things (see below). Its
services appear to have been moved to Neuromancer sometime in 2015, so
it has now been decommissioned (well, doesn't get started up anymore,
at least).

Roles
-----

### Repos

### Mail

#### SpamAssassin

Install SpamAssassin from the repositories like so:

```
apt-get install spamassassin
```

Once this completes, we need to create the spamd user to control
SpamAssassin, as well as a home directory for it at
/var/lib/spamassassin. This can be done via the following commands:

```
mkdir /var/lib/spamassassin
useradd -r -d /var/lib/spamassassin -M -s /sbin/nologin -c 'SpamAssassin' spamassassin
chown spamassassin.spamassassin /var/lib/spamassassin
```

We then need spamd to run in a locked down state, which is achieved with
the command:

```
spamd -d -u spamassassin -x -a -P --virtual-config-dir=/var/lib/spamassassin/%u.prefs
```

We then need to integrate SpamAssassin with Mailman so that it checks
the mail being sent out to the lists. This can be achieved by adding the
following line to /etc/mailman/mm_cfg.py:

```
GLOBAL_PIPELINE.insert(1, 'SpamAssassin')
```

Finally, restart the mailman service to have the change take effect:

```
service mailman restart
```

### Issue Tracker

For issue tracking, CIF uses [Redmine](http://www.redmine.org), an open
source project manager developed for Ruby on Rails.

#### Adding Repositories to Projects

To associate a Github repository with a Redmine project, a mirror for
the repo must first be created on the server.

```
cd /var/lib/redmine/git
git clone --mirror https://github.com/CIF-Rochester/<repo-name>
```

Then, go to the project page in Redmine and do the following:

-   Go to Settings → Repositories tab, add a repository, and set the
    path to `/var/lib/redmine/git/`<repo-name>`.git`
-   Go to the project's GitHub page, go to Settings → Webhooks &
    Services, click "Add Webhook" and enter
    "<https://redmine.cif.rochester.edu/github_hook?project_id=><project id>",
    where the project id is Redmine's project id. Also disable SSL
    verification.
-   Go to Settings → Webhooks & Services and add a service hook for
    Redmine. Then enter the API key and address of the server
    (https://redmine.cif.rochester.edu), the project's name, and check
    the relevant boxes. (This may not be necessary if we're using the
    redmine_github_hook plugin, which is supposedly better than
    GitHub's builtin Redmine service)

#### Issue Tracker Setup

Redmine will require a database backend and Ruby on Rails. For starters,
install Apache and the Passenger module, which will act as a bridge
between Apache and Ruby on Rails.

```
apt-get install apache2 libapache2-mod-passenger
```

##### Issue Tracker Database Setup

Because of potential licensing issues with MySQL, we have decided to go
with the fully open source drop-in replacement MariaDB. A package is not
quite available on Debian 7 Wheezy, so the following steps must be
taken. In future Debian versions there will simply be a `mariadb-server`
package. MariaDB 5.5 and versions below 5.5 are designed to be fully
compatible with the equivalent MySQL version. MariaDB 10.0 introduces
new features and may not be fully compatible with future releases of
MySQL.

```
apt-get install python-software-properties
apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 0xcbcb082a1bb943db
```

When asked about automatically updating software, say no. Now create
`/etc/apt/sources.list.d/mariadb.list` with the following contents:

```
deb http://mirror.jmu.edu/pub/mariadb/repo/5.5/debian wheezy main
deb-src http://mirror.jmu.edu/pub/mariadb/repo/5.5/debian wheezy main
```

Run `apt-get update` and then `apt-get install mariadb-server` to
install MariaDB.

#### Redmine Setup

Redmine 1.x is available in the stable Wheezy repository, but Redmine
2.x is available in back ports. We will install the newer version. Edit
`/etc/apt/sources.list` and add the following line:

```
deb http://ftp.us.debian.org/debian wheezy-backports main
```

Then run

```
apt-get update
```

Install the `redmine-mysql` package to install Redmine with support for
MySQL databases. This will also install Ruby on Rails for us as a
dependency.

```
apt-get -t wheezy-backports install redmine redmine-mysql
```

Also install RMagick and imagemagick for generating image thumbnails for
attachments.

```
apt-get install ruby-rmagick imagemagick
```

When asked to automatically configure the database, select "Yes."
Select "MySQL" as the database type and generate a random password for
the `redmine_default` database user it will create.

##### Passenger Apache Module

Add this line to `/etc/apache2/mods-available/passenger.conf`

```
PassengerDefaultUser www-data
```

Ensure that the Passenger module is enabled with

```
a2enmod passenger
```

##### Default SSL VirtualHost

Follow the steps on [[Enabling HTTPS]].

```
a2enmod ssl
```

Obtain a copy of `cifroot.pem` (necessary for use with LDAP) and place
it in `/etc/ssl/certs/`.

Configure Apache SSL by editing
`/etc/apache2/sites-available/default-ssl`:

-   Change `<VirtualHost _default_:80>` to `<VirtualHost *:80>`
-   Add `ServerName data.cif.rochester.edu` above the `ServerAdmin` line
-   Change `ServerAdmin webmaster@localhost` to
    `ServerAdmin techdirector@cif.rochester.edu`
-   Add
    `Redirect /redmine/ https://redmine.cif.rochester.edu/`
    Under the `ServerAdmin` line
-   Change `AllowOverride None` to `AllowOverride All AuthConfig` under
    the <Directory /var/www/> block

Edit `/etc/apache2/ports.conf`

-   Add `NameVirtualHost *:443` in the `<IfModule mod_ssl.c>` block

##### Redmine VirtualHost

Create a self-signed certificate for Redmine.

`openssl req -new -x509 -days 36500 -nodes -out /etc/ssl/self-signed/data.pem -keyout /etc/ssl/self-signed/data.key`

Now create `/etc/apache2/sites-available/redmine` with the following
contents:

```
<VirtualHost *:80>
    ServerName redmine.cif.rochester.edu
    DocumentRoot /var/www/redmine
    Redirect permanent / https://redmine.cif.rochester.edu/
</VirtualHost>

<VirtualHost *:443>
        ServerName redmine.cif.rochester.edu
        ServerAdmin techdirector@cif.rochester.edu

        DocumentRoot /var/www/redmine
    RailsBaseURI /redmine
    PassengerResolveSymlinksInDocumentRoot on

        ErrorLog ${APACHE_LOG_DIR}/ssl_error_log.redmine

        <IfModule log_config_module>
                TransferLog ${APACHE_LOG_DIR}/ssl_access_log.redmine
        </IfModule>

        ## SSL Engine Switch:
        # Enable/Disable SSL for this virtual host.
        SSLEngine on

        SSLCertificateFile /etc/ssl/self-signed/redmine.pem
        SSLCertificateKeyFile /etc/ssl/self-signed/redmine.key

        # OptRenegotiate:
        # This enables optimized SSL connection renegotiation handling when SSL
        # directives are used in per-directory context.
        #SSLOptions +FakeBasicAuth +ExportCertData +StrictRequire
        <FilesMatch ".(cgi|shtml|phtml|php)$">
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
                BrowserMatch ".*MSIE.*" 
                nokeepalive ssl-unclean-shutdown 
                downgrade-1.0 force-response-1.0
        </IfModule>
</VirtualHost>
```

Enable it with

```
a2ensite redmine
```

##### Redmine Configuration File

Copy the sample configuration file to its production destination.

```
cd /usr/share/redmine/config/
cp configuration.yml.example /etc/redmine/default/configuration.yml
```

##### Redmine Mail Server Configuration

Set the `email_delivery` section in
`/etc/redmine/default/configuration.yml` to

```
delivery_method: :sendmail
```

##### Serving Redmine Publicly

Now symlink the public redmine files to the web server's directory and
symlink plugin assets into the public directory.

```
ln -s /usr/share/redmine/public /var/www/redmine
ln -s /var/cache/redmine/default/plugin_assets/ /usr/share/redmine/public/
```

Apache must be restarted for these changes to take effect.

```
service apache2 restart
```

#### Redmine Configuration

Log in to Redmine at <https://redmine.cif.rochester.edu> as the user
"admin" with the password "admin." Immediately go to My Account →
Change Password to change this password. While you're at it, you can
change the admin user's email address to the tech director address.

Go to Administration → Settings and set "Hostname and path" to
"`redmine.cif.rochester.edu`" and "Protocol" to "HTTPS."

##### Configure Redmine LDAP Authentication

Redmine supports LDAP authentication out of the box, it just needs to be
configure for our domain. First, access
[[Labmaster]] or
[[Labmistress]] and create a user called
"redmine" under Special Users. Ensure that they are a member of the
"Domain Admins" group. This will be the user that Redmine will bind to
Active Directory with, because Active Directory does not support
anonymous binds. Keep track of this user's password.

Next, in Redmine go to Administration → LDAP Authentication and add a
new authentication mode. Enter the following values:

-   Name: Anything you want that's descriptive
-   Host: `labmaster.cif.rochester.edu` or
    `labmistress.cif.rochester.edu`
-   Port: `636` (also check the LDAPS checkbox)
-   Account: `CIF\redmine`
-   Password: The redmine Active Directory user's password
-   Base DN: `DC=cif,DC=rochester,DC=edu`
-   LDAP Filter:
    `(&(objectClass=user)(memberOf=CN=tech staff,OU=LinuxGroups,OU=People,DC=cif,DC=rochester,DC=edu))`
    (This allows only tech staff to sign in)
-   Check "On-the-fly User Creation"

Under Attributes:

-   Login attribute: `sAMAccountName` (this specifies the login name for
    LDAP users, in this case it's the netID)
-   Firstname: `givenName`
-   Lastname: `sn`
-   Email: `mail`

Now all admin users in Active Directory should automatically have access
to Redmine.

##### Configure Redmine Email

Go to Administration → Settings → Email Notifications. Do the following:

-   Set "Emission email address" to `redmine@cif.rochester.edu`
-   Change the email footer's notification preference link from
    `http://hostname/my/account` to
    `https://redmine.cif.rochester.edu/my/account`

It may be a good idea to click "Send a test email" to ensure that it
works.

##### Integrating Redmine with GitHub

Redmine can be notified of changes to repositories on GitHub using the
[redmine_github_hook](https://github.com/koppen/redmine_github_hook)
plugin. Install Git, change to the Redmine plugins directory, clone the
plugin, and restart Redmine/Apache.

```
apt-get install git
mkdir /usr/share/redmine/plugins
cd /usr/share/redmine/plugins
git clone git://github.com/koppen/redmine_github_hook.git
rake redmine:plugins:migrate RAILS_ENV=production
service apache2 restart
```

On the website, go to Administration → Settings → Repositories and make
sure only Git is checked. Then check the "fetch commits" and "enable
ws" options, generate a key (write it down somewhere), and hit save.
Then create a Git mirror directory in `/var/lib/redmine/` that is
readable by the web server and which will set the group for its contents
to be the web server group.

```
mkdir /var/lib/redmine/git
chown www-data /var/lib/redmine/git
chmod g+s /var/lib/redmine/git
```

