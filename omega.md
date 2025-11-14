Omega is the VM that hosts the CIF website. The website can be found at `cif.rochester.edu`. The website uses Wordpress and Apache.
# Specifications
Component | Specs
--- | ---
CPU | N/A
Cores/Threads | 4/4
RAM | 8 GB
Storage | 40 GB
RAID | N/A
IPs | `***.***.167.68`
GPU | None
OS | CentOS 8

# History

Omega is an evolution of the previous iteration of our website, [[Web1]]. All that has changed is porting the website to a VM on Normandy and moving to CentOS from Debian. As such, refer to the [[Web1]] page for installation information.

*The above might not be true, see the section "Configuration?" below.*

# Website Management

Accessing the management portal and how to complete most common tasks can be found on the [[Website-Management]] page.

## Updating PHP
At this time (Dec 2021), CentOS 8 defaults to PHP 7.2. In order to run newer versions of PHP, the EPEL and Remi repositories must be added. This only needs to be done once. 

To add the EPEL repo, run `dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm`.

To add the Remi repo, run `dnf install https://rpms.remirepo.net/enterprise/remi-release-8.rpm`.

Once both of these repos are present, run `dnf module list php` to see the available versions.

For this example, PHP 7.2 will be used. 
First, run `dnf module reset php`.
Then, to enable 7.2, run `dnf module enable php:remi-7.2`.
To install the new version of php, run `dnf install php php-cli php-common php-mysql php-mbstring`.

To check that the PHP version is working, use `php -v`

## Rolling Back PHP
In the event that the website does not cooperate with a newer PHP version, use:
`dnf module reset php`, then:
`dnf remove php php-cli php-common`.

Next, enable the php repo version you intend to use. Then, run `dnf install php php-cli php-common php-mysql php-mbstring`. Should the website need to be restarted, use `apachectl restart`.

## SSL Cert Issues
The SSL Certificates should automatically renew. However, if the site is down due to SSL Certificate issues, you can use this command to manually renew the cert:
```bash
sudo certbot renew --force-renewal -v
```
The `-v` option should theoretically only be for verbose output. However, the certification only worked when the `-v` option was used. This is thoroughly perplexing but perhaps it's better not to think about it.

To view the expiration date of the cert, enter:
```bash
openssl x509 -enddate -noout -in /etc/letsencrypt/live/cif.rochester.edu/cert.pem
```

It has not yet been tested if the result of the force renewal command above will auto-renew. This section will be updated once that is known.

Updating the Certs was done via this method on November 13th, at 2025.  It was discovered that updating of certs will fail if media.cif.rochester.edu does not have a proper A record inside on [[Citadel]], and which is updated in our external DNS server.  

# Configuration?

Most of how Omega was set up mirrors what was done with [[Web1]], all the way back in 2020 on CentOS.  CentOS and Debian have slightly different ways they manage websites via apache.  Specifically, on CentOS, apache2 is referred to as httpd.  It's configuration files can be found in /etc/https/conf for the main files and /etc/https/conf.d for the virtualhost and whatnot.  The main files for the website can be found in /var/www.  In order to restart apache, you must do "systemctl restart httd".  

The website "hosts" four major website, per apache.   
cif.rochester.edu
media.cif.rochester.edu
cdn.cif.rochester.edu
welcome.cif.rochester.edu

For the sake of ease, below, I will refer to cif.rochester.edu as the "main website", media.cif.rochester.edu as "media", cdn.cif.rochester.edu as "cdn", and welcome.cif.rochester.edu as "welcome".  

All of these websites have SSL certs, which are autorenewed through certbot, as can be seen above.  

The main website, media, and cdn are all interlinked, and cannot really operate without each other.  Specifically, media and the main website depend on some style sheets and random images in cdn.  Without these files, the website does not have any form of styling, and will look like a bunch of unformatted text on a white background.  If this is happening to you, make sure that cdn has a proper A record in [[Citadel]].  

Media is set to reject any modifications from anything not connected to the 220 vlan, so things can only be added to it from the lab or the third floor of Anderson.  

welcome.cif.rochester.edu just links to cdn.rochester.edu, and is only kept on to keep certbot happy.  

Since Omega is slated for decommisioning by the end of 2025, much of this information is irrelevent.  


## A note on maintaining the website. 

Much of the issues with Omega stem from it being hosted on CentOS 8, and with it not really being touched since it was set up.  
When people create the new website, it is recommended that peolple install an operating system with in place upgrades. 

The issues with PHP versions that exist with upgrading Omega are, themselves, manageable, but since it wasn't updated after it was installed, this is practically impossible.  I cannot stress how important it is to actually maintain the backend of the website!  It's fine to continue to use wordpress (in fact, it's encouraged), but everything MUST be updated in a way that is not forgotten! 

For some reason, when Omega was set up, CentOS 8 was chosen, despite the fact that CentOS was slated to be discontinued by the end of the year.  CentOS has a number of quirks that make upgrading the website difficult at best, and a nightmare at worst, especially with it being disontinued.  It is not recommended that the new system be based on RHEL, though if you must, please use CIF's prefered RHEl-compatible distro, Rocky Linux (Specifically, in 2026, this will be Rocky Linux 10).  