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

# Configuration?

The configuration does not match what is documented on [[Web1]]. The actual configuration is still being documented, and this section serves as notes before the documentation is completed. Please add to it as new things are discovered.

- Uses nginx and php-fpm instead of apache2?
- Can't find configuration files that get the web server/cdn to run