**Web2 is no longer in service and the information on this page is inaccurate.**

Web2 was a temporary server designed to replace [[web1]] running http://cif.rochester.edu/. It is a gentoo-based jail on [[sunstorm]] Due to technical difficulties, this couldn't be done, but it will likely be brought back when the website is updated. 

Web2 has static IP of `###.###.220.3`

Right now, web2 is running [[rhelp]], accessible at https://rhelp.cif.rochester.edu

## Setup

First, follow the guide for setting up gentoo-based jails on [[sunstorm]].

The software running rhelp is called redmine, which requires (or at least, we run on) ruby on rails, mysql, and apache.

### Installing mysql
First, on FreeBSD, the perror program that mysql wants to install is already a program, so we'll need to move it out of the way first

<pre>
mv /usr/bin/perror /usr/bin/perror.bkp
mv /usr/share/man/man1/perror.1.bz2 /usr/share/man/man1/perror.1.bz2.bkp
</pre>

Then, actually get mysql going
<pre>
emerge mysql
</pre>
Be sure to do the "emerge --config" suggested by the package.

Then, decide what you want to do with the two perror programs. I kept the FreeBSD one, and moved the mysql one to perror-mysql.
<pre>
mv /usr/bin/perror /usr/bin/perror-mysql
mv /usr/share/man/man1/perror.1.bz2 /usr/share/man/man1/perror-mysql.1.bz2
mv /usr/bin/perror.bkp /usr/bin/perror
mv /usr/share/man/man1/perror.1.bz2.bkp /usr/share/man/man1/perror.1.bz2

</pre>

Have mysql start up automatically
<pre>
rc-update mysql add default
</pre>

Then, you can restart the server and make sure it starts up.

### Installing Ruby on Rails
We need to pick a ruby version here. I used 1.9, so in /etc/portage/make.conf, I set

<pre>
RUBY_TARGETS="ruby19"
</pre>

In /etc/portage/package.use, add the following lines to get mysql and ldap support:
<pre>
dev-ruby/activerecord mysql
www-apps/redmine ldap
</pre>

On a clang-based system, before installing redmine, you'll need to 
<pre>
emerge libexecinfo
</pre>
And also set dev-util/ragel and dev-lang/ruby to compile with gcc (in /etc/portage/package.env)

<pre>
emerge redmine
</pre>

Right now, it messes up trying to copy a bad symlink in the hike library, so you'll need to get rid of the offending file somehow before the build. I put a bug report up at https://bugs.gentoo.org/show_bug.cgi?id=472710, so check that first to see if it's been fixed. Otherwise, use the ebuild command (read the manpage) to unpack the files, then remove the bad symlink, then do the rest of the build.

### Installing Redmine
After redmine has been successfully emerged, you first need to copy all the old files over from the previous server
<pre>
cp -R /path/to/old/files /var/lib/redmine/files
</pre>
You'll want to import the backup of the redmine mysql database as well. First, create a redmine user for mysql and a database
<pre>
mysql -u root -p
FLUSH PRIVILEGES
CREATE DATABASE redmine CHARACTER SET utf8;
CREATE USER 'redmine'@'localhost' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON redmine.* TO 'redmine'@'localhost';
exit
</pre>
Note that depending on how you did the backup, some of these may by overwritten by the backup file.

Then, (assuming a mysqldump backup), put your backup in
<pre>
mysql -D redmine -u redmine -p < mysqldump-backup.sql
</pre>
Now, you'll want to configure redmine
<pre>
cd /var/lib/redmine/config
cp database.yml.example database.yml
ee database.yml
</pre>
Change the adapter to mysql2, set the user and password to redmine and its password, and remove non-production options.

<pre>
cp configuration.yml.example configuration.yml
ee configuration.yml
</pre>
Set the email delivery section to:
<pre>
  delivery_method: :smtp
  smtp_settings:
   address: mail.cif.rochester.edu
   port: 25
   domain: cif.rochester.edu
</pre>

Now, do some additional setup stuff, to get a new secret and migrate the old database in
<pre>
cd ..
rake generate_secret_token
RAILS_ENV=production rake db:migrate
</pre>
Finally, since the web server will be using the redmine user, give it permissions to a few things
<pre>
chown -R redmine:redmine files log tmp public/plugin_assets config/database.yml config/configuration.yml
chmod -R 755 files log tmp public/plugin_assets
touch /var/lib/redmine/log/production.log
chown redmine:redmine /var/lib/redmine/log/production.log
</pre>
### Installing apache
Emerging passenger, the connection between redmine and apache, should get apache along with it
<pre>
emerge passenger
</pre>
As suggested by the package, add "-D PASSENGER" to /etc/conf.d/apache2

Now, we'll want to set up a vhost for https://rhelp.cif.rochester.edu

Make sure that [[rhelp]] is pointed to [[web2]] on [[labmaster]], or this won't work well.

<pre>
cd /etc/apache2/vhosts.d
ee rhelp.cif.rochester.edu.conf
</pre>

Add the following:
<pre>
<IfDefine SSL>
<IfModule ssl_module>
NameVirtualHost * :443
<VirtualHost * :443>
    ServerName rhelp.cif.rochester.edu
    DocumentRoot "/var/lib/redmine/public"
    <IfModule passenger_module>
        RailsBaseURI /
        RailsEnv production
        <Directory /var/lib/redmine/public>
            SetEnv RAILS_ENV production
            Order deny,allow
            Allow from all
        </Directory>
    </IfModule>

    SSLEngine on
    SSLCipherSuite HIGH
    SSLCertificateFile /etc/ssl/apache2/star.cif.rochester.edu.pem
    SSLCertificateKeyFile /etc/ssl/apache2/star.cif.rochester.edu.key
    SSLCertificateChainFile /etc/ssl/apache2/cifserver.pem
</VirtualHost>
</IfModule>
</IfDefine>

<VirtualHost * :80>
    ServerName rhelp.cif.rochester.edu
    Redirect permanent / https://rhelp.cif.rochester.edu
</VirtualHost>
</pre>
This will set up ssl use, use /var/lib/redmine/public as the directory to use, and redirect all http connections to https.

Now, get the appropriate SSL certificates, and stick them in the /etc/ssl/apache2 directory, so this can work!
### Integrating with GitHub
This roughly follows the guides at http://www.redmine.org/projects/redmine/wiki/HowTo_simply_keep_Redmine_in_sync_with_GitHub, https://github.com/koppen/redmine_github_hook, and http://www.redmine.org/projects/redmine/wiki/Plugins.

First, you'll need to install json
<pre>
emerge json
</pre>
Grab the latest code off of https://github.com/koppen/redmine_github_hook, and put it in the directory /var/lib/redmine/plugins/redmine_github_hook

Now, migrate plugins
<pre>
cd /var/lib/redmine
rake redmine:plugins:migrate RAILS_ENV=production
</pre>
You'll now want to start up apache...
<pre>
rc-update add apache2 default
</pre>
Restart the jail and go to the website

On the website, go to Administration->Settings->Repositories.

Make sure only git is checked, and check the "fetch commits" and "enable ws" options, and generate a key (and save it)

Finally, hit save

Now, in the /var/lib/redmine directory, get a git mirror
<pre>
mkdir git
cd git
git clone --mirror https://github.com/CIF-Rochester/CIFReader2
</pre>
Repeat the last line for each of CIF's repositories you want to mirror on rsync

Then, give redmine full permissions
<pre>
cd ..
chown -R redmine:redmine git
</pre>
For each project, go to the repository tab, add a repository, and set the path to /var/lib/redmine/git/<repo-name>.git

For each project, go to the project's github, go settings->Service Hooks->Webhook URLS, and enter "https://rhelp.cif.rochester.edu/github_hook?project_id=<project id>", where the project id is redmine's project id.

For each project, go to the project's github, go settings->Service Hooks->redmine, and enter the api key and address of the server (https://rhelp.cif.rochester.edu), and the project's name, and the relevant boxes.
## Maintenance
To add a user, simply enter their netID as their username, and their first and last name, and they should be able to log into it via ldap from there

Only add people outside of CIF accounts if it is absolutely necessary.

To restart the rails application, you don't need to restart all of apache, just create the file /var/lib/redmine/tmp/restart.txt
## TODOs
* Get everyone to start using this again!
* Get SSL certificates that aren't expired, and that (ideally) aren't signed by us!
