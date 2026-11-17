The VM managing CIF User Webpages, and counters for the webpages aforementioned!

The source code for this project, is available here: https://github.com/CIF-Rochester/userpages
Basically, it's just a shell script that runs once per day, to pull all users, and create a dynamic HTML file that lists all of them in a directory, sorted by class type (Board, Full Members, Lab Members).  

The counter repository has not been made yet, but will be soon.  That is basically just a php script.  



## Hardware
Component | Specs
--- | ---
System | KVM/QEMU Standard PC
CPU | QEMU Virtual (8) @ 2.80 GH
Cores/Threads | (8/8)
RAM | 8 MiB
Storage | 32GB virtual disk.  
IP | br0: $$$.$$$.253.103
OS | Debian 13

## Installation

The installation for this one is fairly straightforward.  It's pretty much a standard VM, with one thing in it, the code for the the userpages.  

You will need to install some things
```
sudo apt-get install freeipa-client sudo nfs-common apache php libapache2-mod-php php-cli
```

First things first, kerberize the machine!  This must be done, due to how the userpages work.  

```
sudo ipa-client-install
```

Then, you'll need to set up automounting inside of the `/etc/fstab` file

``` 
sudo nano /etc/fstab
```
and add this line
```
lal.cif.rochester.edu:/mnt/nfs_share    /home   nfs     defaults        0       0
```

You can see if this worked by running
```
sudo mount -a
```

If it ran successfully, the NFS drive should be available in /home.  You do not have to, but I would recommend restarting your computer to make sure this worked properly.  

### The actual userpages stuff,  


The userpages script is stored inside of `/web`.  You should be able to just git clone from that repository if you need, or just copy and past the script into `/web/userpage_generate.sh`.  It's really not a complicated script...

Then, you'll want to run that script on a crontab.  I'd recommend having this done by root, so 

```
su -
```

```
crontab -e
```
Then, choose nano, and add the following line.  2:30 AM is an arbitrary time, so is definitely possible to change.  
```
30 2 * * * /web/userpage_generate.sh >/dev/null 2>&1
```

Then, we have to start working with apache

You will need to enable a few modules: 
```
sudo a2enmod proxy proxy_http rewrite
```
```
sudo nano /etc/apache2/conf-enabled/user-websites.conf
```
This is what actually serves /users, and handles the users under there.  
```
AliasMatch ^/users/?$ /web/users/index.html

AliasMatch ^/users/([A-Za-z0-9._-]+)/?$ /home/$1/www/
AliasMatch ^/users/([A-Za-z0-9._-]+)(/.*)$ /home/$1/www$2

<Directory "/web/users">
    Require all granted
</Directory>

<DirectoryMatch "^/home/[^/]+/www">
    Options +Indexes
    AllowOverride None
    Require all granted
</DirectoryMatch>

```

And, we'll need a virtualhost, 
```
sudo nano /etc/apache2/sites-enabled/users.conf
```
It is just a 302 to /users, where the conf from before serves.  
```
<VirtualHost *:80>
    ServerName users.cif.rochester.edu

    RedirectMatch 302 ^/$ /users
</VirtualHost>
```

And, that should be everything for the userpages stuff!  

Make sure to restart apache and make sure there are no errors: 
```
sudo systemctl restart apache2
```

### Now, for the counter stuff!

Set up an apache virtuahost file: 
```
sudo nano /etc/apache2/sites-enabled/counter.conf 
```

```
<VirtualHost *:80>
    ServerName counter.cif.rochester.edu
    DocumentRoot /var/www/counter
    <Directory /var/www/counter>
        Options FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>
    RewriteEngine On
    RewriteRule ^/([0-9]+)/?$ /counter.php?id=$1 [END,QSA]
    ErrorLog ${APACHE_LOG_DIR}/counter-error.log
    CustomLog ${APACHE_LOG_DIR}/counter-access.log combined
</VirtualHost>
```

Then, of course, put the proper files into /var/www/counter!
I'll make a repository for this shortly after I clean up the code a little bit, for it is very much a mess, as I cannot really program in PHP.  

It's based off of the code from here: http://www.cellbiol.com/scripts/free-counter-script/free-website-counter-script.php, but updated to use modern php.  

You will need to figure out what version of php you are using, and enable it's module for apache: 
```
php -v
```
Then, taking that php major version (like 8.4), enable the corresponding module.  On debian 13, this is 8.4, change as needed.  
```
sudo a2enmod php8.4
```

of course, restart apache, and make sure there are no errors

```
sudo systemctl restart apache2
```


### on [[eta-vm]]

Make sure mod_proxy and mod_rewrite are enabled on [[eta-vm]].  They should be already, but it's worth a check.  If they're not or you're doing this to another computer...
```
sudo a2enmod proxy proxy_http rewrite
sudo systemctl restart apache2
```

You will need to add a virtualhost or two to [[eta-vm]], such that the website will be accessible from outside the University.  
I called these `users.conf` and `counter.conf`

```
sudo nano /etc/apache2/sites-enabled/users.conf
```

```
<VirtualHost *:80>
    ServerName users.cif.rochester.edu
    ProxyPreserveHost On
    ProxyPass / http://$$$.$$$.253.103:80/   
    ProxyPassReverse / http://$$$.$$$.253.103:80/
</VirtualHost>

```

And, 
```
sudo nano /etc/apache2/sites-enabled/counter.conf
```

```
<VirtualHost *:80>
    ServerName counter.cif.rochester.edu
    ProxyPreserveHost On
    ProxyPass / http://$$$.$$$.253.103:80/
    ProxyPassReverse / http://$$$.$$$.253.103:80/
</VirtualHost>

```


and of course, 
```
sudo systemctl restart apache2
```
And, see if you can go to http://counter.cif.rochester.edu.  and http://users.cif.rochester.edu: 

Note, you will get a 403 if you just visit the counter page!  If you want to make sure it's working beyond that, you have to go to http://counter.cif.rochester.edu/NUMBER.  I'd recommend using 1 for this purpose.  

Then if you can view both, you can enable ssl, and pull a cert: 

```
sudo certbot --apache -d users.cif.rochester.edu
sudo certbot --apache -d counter.cif.rochester.edu
```

And, certbot and apache should do the rest for you!  

You should be able to visit https://users.cif.rochester.edu and https://counter.cif.rochester.edu now!  


And, you should be all set!  Userpages should now be publically accessible!  May people have the ability to have personal webpaged WITH counters!  : )