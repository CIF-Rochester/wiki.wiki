[[Milk2]] is a VM, running on [[Leslie]].  It is presently serving as the web server for the Music Interest Floor, serving the domain https://mif.cif.rochester.edu .  

It is thus named because it is the second VM called "Milk", after the first one had some *minor* configuration errors.  Milk is *very* important to MIF, hence the relation, and the namesake.  

On November 5th, 2026, at early in the morning, Milk2 was migrated to [[Hosnian]], and thusly renamed [[milk]].  The configuration of the site itself is elsewise *mostly* the same, but just renamed.  (IPs have changed, etc.  I'll write this down in the future, surely).  

## Hardware
Component | Specs
--- | ---
System | KVM/QEMU Standard PC.  
CPU | Intel(R) Core(R) i7-6700 @ 4 GHz
Cores/Threads | (2/2)
RAM | 4 GB DDR5
Storage | 40GB virtual disk.  
IP | br0: ###.###.167.72
OS | Debian 13

## Installation.  

The information on how to install a VM is contained on [[Leslie]].  Likely, this information will migrate to a new home in the future.  This page will be updated to reflect that fact, once it happens.  (Which will likely be when [[leslie]] is decommissioned, and replaced by another, more powerful, server.  

I presume you've already set up the IP address to be ###.###.167.72.  

## Wordpress.  

For some bizarre reason, we decided to follow the Debian guide for installing wordpress on a machine.  (https://wiki.debian.org/WordPress?pow_referer=https%3A%2F%2Fwww.google.com%2F)
This is not recommended (Especially due to the support for multi-site installs).  If you were to replicate this on another machine, please do it in a more standard way.  

So, you will need a few files: 

```
apt-get install wordpress curl apache2 mariadb-server
```

Then, run the following script: 
```
bash /usr/share/doc/wordpress/examples/setup-mysql -n wordpress mif.cif.rochester.edu
```

In theory, this will set up everything you need.  In practice... it fails in that regard.  

You will likely have to set up the wordpress database, and set up a user.  

```
sudo mysql -u root -p
```

Then, run the following in mariadb, changing password as need be
```
CREATE DATABASE wordpress;
CREATE USER 'wordpress'@'localhost' IDENTIFIED BY 'PASSWORD';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Then, remove the file at `/etc/wordpress/config-mif.cif.rochester.edu.php`

and run 
```
bash /usr/share/doc/wordpress/examples/setup-mysql -n wordpress mif.cif.rochester.edu
```
again. 

If that succeeds, you will have to do a few more setup things:  

Likely, you will have to create a new directory in `/srv` called `/srv/www`
```
sudo mkdir /srv/www
```
Then, another directory inside of there called "/srv/www/wp-content"
```
sudo mkdir /srv/www/wp-content.  
```

Then, copy the contents of `/var/lib/wordpress/wp-content` to `ls /srv/www/wp-content/mif.cif.rochester.edu/`
```
sudo cp -r /var/lib/wordpress/wp-content /srv/www/wp-content/mif.cif.rochester.edu
```

And, change the ownership of some directories and permissions.  
```
sudo chown -R www-data:www-data /srv/www/
sudo chmod -R 755 /srv/www
```

From there, edit `/etc/wordpress/config-mif.cif.rochester.edu.php`
```
nano /etc/wordpress/config-mif.cif.rochester.edu.php
```

To change the `WP_CONTENT_DIR` definition to `/srv/www/wp-content/mif.cif.rochester.edu`.  

Then, from there, make a new apache virtualhost definition at `/etc/apache2/sites-enabled/mif/conf`

```
sudo nano /etc/apache2/sites-enabled/mif/conf
```

```
## Virtual host VirtualDocumentRoot

        NameVirtualHost *:80

        <VirtualHost *:80>
        UseCanonicalName Off
        VirtualDocumentRoot /usr/share/wordpress
        Options All

<Directory /usr/share/wordpress>
    AllowOverride FileInfo
    Require all granted
</Directory>

<Directory /srv/www/wp-content/mif.cif.rochester.edu>
        Options FollowSymLinks
        Require all granted
    </Directory>
        # wp-content in /srv/www/wp-content/$0
        RewriteEngine On
        RewriteRule ^/wp-content/(.*)$ /srv/www/wp-content/%{HTTP_HOST}/$1
        </VirtualHost>

```

You will need to enable a few modules to make that configuration work: 
```
sudo a2enmod rewrite
sudo a2enmod vhost_alias
```

Then, of course, restart your apache service
```
sudo systemctl restart apache2
```

Now, at this venture, if everything went well, you should be able to start setup for the new website!  

**On a computer connected to the 220 network with a GUI**, add a new line in your hosts file to point mif.cif.rochester.edu to ###.###.167.72.  
```
###.###.167.72 mif.cif.rochester.edu
``` 

Then, go to http://mif.cif.rochester.edu, to set up the wordpress site.  
I'd recommend setting up two users, the primary being cifadmin, with the standard account, (Name Being "CIF "Admin Account (Do Not delete)", with the display name being "CIF").  The other user should be called "musicinterestfloor", with login credentials MIF can use.  Encourage them to change the password at their earliest convenience.  

You should install a few plugins, to make your and their life easier.  Namely, 
```
Rank Math SEO
Redirection
WP fail2ban
```

To get redirection to work, you will have to edit a file on [[milk2]]
```
nano /etc/wordpress/htaccess 
```
To uncomment things until it looks like this:
```
# For rewrite rules needed for making Wordpress URL friendly
# See Options -> Permalinks for details and please use the defaults,
# especially in mind when hosting several blogs on one machine!

##
## Configuration for a single blog hosted on / (root of the website)
##
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>

##
## Configuration for a multi-site wordpress installation using subdomains
##
#<IfModule mod_rewrite.c>
#RewriteEngine On
#RewriteBase /
#RewriteRule ^index\.php$ - [L]
## uploaded files
#RewriteRule ^files/(.+) wp-includes/ms-files.php?file=$1 [L]
## real files dealt directly
#RewriteCond %{REQUEST_FILENAME} -f [OR]
#RewriteCond %{REQUEST_FILENAME} -d
#RewriteRule ^ - [L]
## other go through index.php
#RewriteRule . index.php [L]
#</IfModule>
```

If you ever needed to have multiple websites on the computer, you'd have to modify this slightly.  

Restart the apache service, and make sure the redirect plugin works.  
```
sudo systemctl restart apache2
```

After that, go back to the new Wordpress site on the computer to which you edited the /etc/hosts file on, since you will need to change a few settings to get https working.  

Namely, `WordPress Address (URL)` & `Site Address (URL)` will have to be changed to `https://mif.cif.rochester.edu`

And, *hopefully* that should be everything that is needed on [[Milk2]]! 

### Setup on [[Ward]].  

Now, it's time for the stuff that is needed on [[Ward]]!  Due to the way our network works, only two IP addresses have access to port 80 and port 443.  Due to this fact, [[Ward]] exists as a proxy, something we'll have to configure to forward milk.cif.rochester.edu to the proper location.  

Of note, here, is that no IP addresses can be prevented from viewing the site, since everything on [[Ward]] goes through SSLH, to support Minecraft Servers.  

Create a new file `/etc/apache2/sites-enabled/mif.conf`
```
sudo nano /etc/apache2/sites-enabled/mif.conf 
```

```
<VirtualHost *:80>
    ServerName mif.cif.rochester.edu
    ProxyPreserveHost On
    RequestHeader set X-Forwarded-Proto "https"
    ProxyPass / http://###.###.167.72:80/
    ProxyPassReverse / http://###.###.167.72:80/
</VirtualHost>
```

From there, you'll have to restart apache, then install a few things.  
```
sudo systemctl restart apache2
```

then, 
```
sudo apt-get install certbot python3-certbot-apache
```

Then, run the certbot command, answering questions as need be, 
```
sudo certbot --apache -d mif.cif.rochester.edu
```

You should check this, but it will modify `/etc/apache2/sites-enabled/mif.conf`, and create `/etc/apache2/sites-enabled/mif-le-ssl.conf`

New `/etc/apache2/sites-enabled/mif-le-ssl.conf`
```
<VirtualHost *:80>
    ServerName mif.cif.rochester.edu
    ProxyPreserveHost On
    ProxyPass / http://###.###.167.72:80/
    ProxyPassReverse / http://###.###.167.72:80/
RewriteEngine on
RewriteCond %{SERVER_NAME} =mif.cif.rochester.edu
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>

```

New `/etc/apache2/sites-enabled/mif-le-ssl.conf`
```
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName mif.cif.rochester.edu
    ProxyPreserveHost On
    RequestHeader set X-Forwarded-Proto "https"
    ProxyPass / http://###.###.167.72:80/
    ProxyPassReverse / http://###.###.167.72:80/

SSLCertificateFile /etc/letsencrypt/live/mif.cif.rochester.edu/fullchain.pem
SSLCertificateKeyFile /etc/letsencrypt/live/mif.cif.rochester.edu/privkey.pem
Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
</IfModule>
```

Then, of course, restart apache
```
systemctl restart apache2.  
```

### DNS Setup
On [[Distress]], add a new A record for `mif.cif.rochester.edu`, and point it to ward's IP (`###.###.167.69`).  

### Finalization.  
Then, from any computer (If you choose to use the one that has the mif.cif.rochester.edu line in the /etc/hosts file, comment or delete that line), attempt to view the website via https://mif.cif.rochester.edu.  If that doesn't work, try using the "dig" command to see if your computer is checking it in DNS properly.  Barring that, attempt the standard suite of tests to see if you are reaching [[Milk2]], or if you are getting stuck on Ward.  

Also make sure your redirections work, that you set up before.  I'd recommend adding one that goes from https://mif.cif.rochester.edu/cif to https://cif.rochester.edu.  It should be all good to go.  