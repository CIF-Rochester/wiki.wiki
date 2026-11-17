[[milk3-vm]] is a VM, running on [[Hosnian]].  It is presently serving as the web server for the Music Interest Floor, serving the domain https://mif.cif.rochester.edu . 

It is thus named because it is the fourth VM called "Milk", and the second to exist on [[Hosnian]].  After the previous VM [[milk-vm]] and what it was copied from [[Milk2]] got hacked.  While we could have recovered the website, it was deemed easier and less time consuming to remake everything from scratch. 


## Hardware
Component | Specs
--- | ---
System | KVM/QEMU Standard PC.  
CPU | Intel(R) Core(R) i7-6700 @ 4 GHz
Cores/Threads | (4/4)
RAM | 4 GB DDR5
Storage | 32GB virtual disk.  
IP | br0: $$$.$$$.254.101
OS | Debian 13


## Installation.  

The information on how to install a VM is contained on [[Hosnian]]. (Or at least, will be in the near future).  
I presume you've already set up the VM, and set the IP address to be `$$$.$$$.254.101`. 

If you so desire to use CIF's Debian mirror on this machine (Which you should), you will need to add a line to the hosts file: 
```
$$$.$$$.254.1    debian.cif.rochester.edu
```
This is due to some interesting loopback schenaniganry, relating to how [[Hosnian]] is set up.  

## Wordpress.  

Unlike [[Milk2]] we didn't follow the Debian Install guide for this one, much to our pleasure.  


So, you will need a few files from apt...

```
apt-get install wget curl fail2ban rsyslog apache2 mariadb-server mariadb-client php libapache2-mod-php php-cli php-common php-zip php-curl php-mysql php-xml php-mbstring php-gd
```

Then, you'll need the latest Wordpress Distribution, 
```
wget -O wordpress-latest.tar.gz https://wordpress.org/latest.tar.gz
```

Then, extract it, 
```
sudo tar -xzf wordpress-latest.tar.gz -C /var/www/html/
```

And remove the tarball
```
rm -f wordpress-latest.tar.gz
```

You'll need to change some permissions around: 
```
sudo chown -R www-data:www-data /var/www/html/wordpress/
sudo find /var/www/html/wordpress -type d -exec chmod 755 {} \;
sudo find /var/www/html/wordpress -type f -exec chmod 644 {} \;

```

Now, onto database setup!  

You'll want to secure things down a little bit.  Especially given recent events, more security betterer.  We have it set up to remove root accounts accessible from remote hosts, remove anonymous user accounts, and remove the default test database.  
```
sudo mariadb-secure-installation
```

Then, to set up the database we need.  
```
sudo mariadb
```
Replacing PASSWORD with a randomly generated string, 
```
CREATE DATABASE wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'PASSWORD';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Now, we'll need to set up the wordpress database settings.  

```
cd /var/www/html/wordpress/
```
```
sudo mv wp-config-sample.php wp-config.php
```
```
sudo nano wp-config.php
```

Changing things to be the following, changing PASSWORD for the string you generated earlier.  
```
define( 'DB_NAME', 'wordpress' );
define( 'DB_USER', 'wpuser' );
define( 'DB_PASSWORD', 'PASSWORD' );
define( 'DB_HOST', 'localhost' );
define( 'DB_CHARSET', 'utf8mb4' );
define( 'DB_COLLATE', '' );
```
You will also want to run the following command, pasting its output into the config.php file you were just editing.  
```
wget -qO- https://api.wordpress.org/secret-key/1.1/salt/
```
Just to make things more secure!  : )

Now, we need to edit apache a little bit to make it work for us.  

Specifically, we need to make it so that wp-fail2ban can see the IPs that things are actually coming from, for login purposes.  
```
nano /etc/apache2/conf-enabled/remoteip.conf
```

```
RemoteIPHeader X-Forwarded-For
RemoteIPTrustedProxy $$$.$$$.254.1

```


Then, we need to create our actual vhost file.  Of note, remember to change things to restrict to the right IP Address!  `###.###` with the first University of Rochester Domain.  This VHost file restricts access to the login page to within the University of Rochester network, something which is highly recommended.  
```
/etc/apache2/sites-enabled/mif.conf 
``` 

```
<VirtualHost *:80>
    ServerName mif.cif.rochester.edu
    ServerAlias mif_test.cif.rochester.edu
    DocumentRoot /var/www/html/wordpress

    <Directory "/var/www/html/wordpress">
        AllowOverride All
        Require all granted
    </Directory>

    <FilesMatch "^(wp-login|xmlrpc)\.php$">
        Require all denied
        Require expr "%{REMOTE_ADDR} -strmatch '10.*' || %{REMOTE_ADDR} -strmatch '###.###.*' || %{HTTP:X-Forwarded-For} -strmatch '10.*' || %{HTTP:X-Forwarded-For} -strmatch '###.###.*'"
    </FilesMatch>


    ErrorLog ${APACHE_LOG_DIR}/wordpress.error.log
    CustomLog ${APACHE_LOG_DIR}/wordpress.access.log combined
</VirtualHost>

```

Then, restart apache2
```
sudo systemctl restart apache2
```

Then, set up a conf file on [[Hosnian]], forwarding things from that IP 
```
/etc/apache2/sites-enabled/mif.conf
```

```
<VirtualHost *:80>
    ServerName mif.cif.rochester.edu
    ProxyPreserveHost On
    ProxyPass / http://$$$.$$$.254.101:80/
    ProxyPassReverse / http://$$$.$$$.254.101:80/
</VirtualHost>

```

Then, pull a cert for the new website with certbot, in the usual manner on [[Hosnian]].  

This will create a new file on [[Hosnian]], `/etc/apache2/sites-enabled/mif-le-ssl.conf`.  You will need to edit that file to look a little bit like the following: 
```
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName mif.cif.rochester.edu
    ProxyPreserveHost On
    ProxyAddHeaders On
    ProxyPass / http://$$$.$$$.254.101:80/
    ProxyPassReverse / http://$$$.$$$.254.101:80/
    RequestHeader set X-Forwarded-Proto "https"
SSLCertificateFile /etc/letsencrypt/live/mif.cif.rochester.edu/fullchain.pem
SSLCertificateKeyFile /etc/letsencrypt/live/mif.cif.rochester.edu/privkey.pem
Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
</IfModule>
```

Now, you'll need to make the website understand that it behind a proxy, and SSL.  You will need to edit this file: 
```
nano /var/www/html/wordpress/wp-config.php
```
Adding these lines
```
if (isset($_SERVER['HTTP_X_FORWARDED_PROTO']) && $_SERVER['HTTP_X_FORWARDED_PROTO'] === 'https') {
    $_SERVER['HTTPS'] = 'on';
}
if (isset($_SERVER['HTTP_X_FORWARDED_FOR'])) {
    $http_proxy_ips = explode(',', $_SERVER['HTTP_X_FORWARDED_FOR']);
    $_SERVER['REMOTE_ADDR'] = trim($http_proxy_ips[0]);
}

define('WP_HOME', 'https://mif.cif.rochester.edu');
define('WP_SITEURL', 'https://mif.cif.rochester.edu');


```


Then, you should be all set to start setting up on the GUI side!  You will need to come back to the CLI to do a few things, though.  

Do the default setup, then add a few plugins.  Namely, the "redirection" plugin, and "WP Fail2Ban".  

Security good, and these help us do that.  

You'll need to copy some stuff over from these plugins, in order to finish setting up fail2ban.  

```
cp /var/www/html/wordpress/wp-content/plugins/wp-fail2ban/filters.d/* /etc/fail2ban/filter.d/
```

Then, to create the jail conf: 
```
/etc/fail2ban/jail.d/wordpress.local
```

```
[wordpress]
enabled  = true
port     = http,https
filter   = wordpress-hard
logpath  = /var/log/auth.log
maxretry = 3
findtime = 600
bantime  = 3600
```

Then, you'll need to edit some things to make redirections work: 
```
nano /var/www/html/wordpress/.htaccess
```
And append this to the bottom: 
```
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>
```

Then, enable rewrite and restart apache!
```
sudo a2enmod rewrite
sudo systemctl restart apache2
```




At this point, you should be able to restart fail2ban, and everything should just work!  

If you want to test it, try logging into the wordpress site and seeing if your log in is marked in `/var/log/auth.log`.  If it is, with the correct IP, great!  Feel free to continue on in your endeavor of creating your website!  : )


### DNS Setup

On [[Distress]], add a new A record for `mif.cif.rochester.edu`, and point it to Hosnian's IP (`###.###.167.69`). 


Also make sure your redirections work, that you set up before.  I'd recommend adding one that goes from https://mif.cif.rochester.edu/cif to https://cif.rochester.edu.  It should be all good to go.  
