**We're in the process of migrating the wiki from Wiki-the-server to GitHub, after which
Wiki will be decommissioned and this page will become obsolete.**

Wiki is the server that hosts the wiki you're looking at right now!
This server was set up in September 2013. The users on the server are
root and techd, which share a password, the same as the password for the
root mysql user. For this password, access the [[Password
List]]. This server was especially chosen NOT
to be part of the [[Virtualization
Project]] because if something goes
wrong, we want this wiki to be available for diagnostics no matter what!
The server is set up on the UR Cisco Switch, and has a static IP of
128.151.220.42 (Because it has the answer to everything!).
[[labmaster]] assigns it the public name
wiki.cif.rochester.edu at this IP address.

Current Issues
--------------

-   Some sort of automation for the backup would be nice, as we're
    putting a lot of useful and important information on here, and
    should back up frequently.

Setup
-----

### Web Server

First, install MySQL and PHP.

```
apt-get install mysql-server php5 php5-intl php5-mysql php5-ldap
```

### Wiki Software

For the wiki itself, I installed MediaWiki into the root htdocs
directory, and also put the [LDAP
extension](http://www.mediawiki.org/wiki/Extension:LDAP_Authentication)
on. After setting up the initial server by simply visiting the webserver
and following the instructions, I added the following code to
LocalSettings.php to get users to login to work via a [[CIF
Account]]:

```
require_once( "$IP/extensions/LdapAuthentication/LdapAuthentication.php" );
$wgAuth = new LdapAuthenticationPlugin();
$wgLDAPDomainNames = array( "cif" );
$wgLDAPServerNames = array( "cif" => "labmaster.cif.rochester.edu" );
$wgLDAPUseLocal = false;
$wgLDAPEncryptionType = array( "cif" => "ssl" );
$wgLDAPSearchStrings = array( "cif" => "USER-NAME@cif.rochester.edu" );
$wgLDAPSearchAttributes = array( "cif" => "sAMAccountName" );
$wgLDAPBaseDNs = array( "cif" => "dc=cif,dc=example,dc=com" );
$wgLDAPGroupBaseDNs = array( "cif" => "ou=Users,dc=cif,dc=example,dc=com" );
$wgLDAPUserBaseDNs = array( "cif" => "ou=People,dc=cif,dc=example,dc=com" );
$wgLDAPDebug = 1;
$wgDebugLogGroups['ldap'] = '/var/log/mediawiki_ldap_debug.log';
$wgLDAPGroupUseFullDN = array( "cif"=>true );
$wgLDAPLowerCaseUsername = array( "cif" => true );
$wgLDAPGroupUseRetrievedUsername = array( "cif" => false );
$wgLDAPGroupObjectclass = array( "cif"=>'group' );
$wgLDAPGroupAttribute = array( "cif"=>'member' );
$wgLDAPGroupNameAttribute = array( "cif"=>'cn' );
$wgLDAPGroupSearchNestedGroups = array( "cif"=>true );
```

Documentation on a lot of that stuff is available
[here](http://www.mediawiki.org/wiki/Extension:LDAP_Authentication/Configuration_Options).
It was then necessary to run the script at
`/var/www/maintenance/update.php` to update the database to fit with
the new login settings.

#### Infobox Extension

First, the [Scribunto
Extension](http://www.mediawiki.org/wiki/Extension:Scribunto) will need
to be installed. Download a copy of it and extract it the the MediaWiki
extensions directory.

```
mv `<scribunto-file>`.tar.gz Scribunto.tar.gz
tar -xzf `<scribunto-file>`.tar.gz -C /var/www/extensions
```

Add the following lines to `LocalSettings.php`:

```
require_once( "$IP/extensions/Scribunto/Scribunto.php" );
$wgScribuntoDefaultEngine = 'luastandalone';
```

Now we need CSS for the infoboxes. Copy the infobox styles from
<https://en.wikipedia.org/w/index.php?title=MediaWiki:Common.css&action=edit>
to
<https://wiki.cif.rochester.edu/index.php?title=MediaWiki:Common.css&action=edit>
(you will need sysop permissions for this).

Then go to <https://en.wikipedia.org/wiki/Special:Export>, ignore the
"Add pages from category" field, enter "Template:Infobox" into the
text box, check "Include only the current revision, not the full
history", "Include templates", and "Save as file," and then export. This
will download an XML file which you will need to import to our Wiki at
<https://wiki.cif.rochester.edu/index.php/Special:Import>.

Next, we can create a custom infobox for CIF servers by creating
a `Template:Infobox CIF Server`
page and pasting the following starter code:

```
{{ infobox
| title   = {{{Name|<includeonly>{{PAGENAME}}</includeonly>}}}
| image   = {{{Image|}}}
| caption = {{{Caption|}}}

| header1 = General

| label2 = IP
| data2 = {{{IP|}}}
| label3 = Purpose
| data3 = {{{Purpose|}}}
| label4 = Kerberized logins
| data4 = {{{Kerberized logins|}}}
| label5 = AFS client
| data5 = {{{AFS client|}}}
| label6 = Predecessor
| data6 = {{{Predecessor|}}}
| label7 = Successor
| data7 = {{{Successor|}}}

| header8 = Hardware

| label9  = Model
| data9 = {{{Model|}}}
| label10 = Architecture
| data10= {{{Architecture|}}}
| label11 = Processor
| data11 = {{{Processor|}}}
| label12 = Memory
| data12 = {{{Memory|}}}
| label13 = Storage
| data13 = {{{Storage|}}}

| header14 = Software

| label15 = OS
| data15 = {{{OS|}}}
| label17 = Packages
| data17 = {{{Packages|}}}

}}
```

### Installing CIF Root CA Certificate

In order to get the LDAP connection to labmaster to work over SSL, we
need to make wiki trust labmaster's certificate. Since this is signed
by the CIF's root CA certificate, rather than a standard root CA
certificate, we need to install this on wiki. Download the current root
certificate off the CIF website, and extract the parts between
"-----BEGIN CERTIFICATE-----" and "-----END
CERTIFICATE-----" (NOTE: you actually need to keep these two
lines), and put this in a certificate file. Now, you just need to get
ldap to use this file. Edit /etc/ldap/ldap.conf and add the following
line:

```
TLS_CACERT <full path to cifroot.crt>
```

Note that this means ldap will ONLY work for our servers, which is what
we want in this case, since we shouldn't be authenticating against
anything else. If this changes, and for some reason we want to do ldap
authentication to something not on our Root CA, you will need to
concatenate the other needed certificates into one file, and set
TLS_CACERT to this file.

### Setting up HTTPS

See [[Enabling HTTPS]].

### Backing Up

To perform a backup of the database, including the actual text data, run

```
mysqldump --all-databases -u root -p
```

and (if you wish) compress that into something more manageable. To
perform a backup of relevant files, including those uploaded to the
server, simply backup the entire web directory in /var/www.

### Restoring Backup

Import dump into mysql

```
mysql -u root -p < db_bak.sql
```

Copy over LocalSettings.php, images directory, and extensions directory
Get logo file and favicon, and put them in the right places

TODOs
-----

-   Improve caching/precompiling of php files for faster page loading
-   Automate the backup process
-   Have the LDAP login data replicated/cached
-   Perform kernel and bootloader updates (too risky to do over the
    summer)

Maintenance Log
---------------

-   On 5/10/17 (into 5/11/17, 'cause I keep weird hours...), our
    MediaWiki installation was updated to 1.28.2. To make this work, PHP
    was upgraded to 5.5.38 and the LdapAuthentication was updated to its
    latest version.

References
==========

* [[Servers]]
* <http://trog.qgl.org/20110815/setting-up-infobox-templates-in-mediawiki/>
