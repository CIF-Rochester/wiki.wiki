# Preliminary Setup
## Obtaining a Server Keytab
Each server will need a keytab to authenticate with. If one does not already exist for the server, access the kerberos domain controller ([[Labmistress]]) and create a user for the server in Active Directory under the Special Users group following these instructions:
* First name should be <username>
* Login name should be host/<full domain name>
* The pre-Windows 2000 login name should be <username>
* Generate a random password. You will need to keep track of it until this section is complete, but it won't be needed afterward.
* Uncheck "User must change password at next logon" and check "Password never expires"

Then run the following command as an administrator from the domain controller:
<pre> setspn -A host/[full domain name] [username] </pre>

Then run (also as an administrator):

<pre> ktpass -out C:\Users\[your username]\Desktop\[username].keytab -princ host/[full domain name]@CIF.ROCHESTER.EDU -mapuser [username] -pass * -pType KRB5_NT_PRINCIPAL -crypto All </pre>

Now copy the keytab to the server. This can be done using WinSCP.

If there is no <tt>/etc/krb5.keytab</tt>, copy the new keytab there. Otherwise run the following (note that these commands require Kerberos to be installed. You may want to run these after completing the installation steps for your distribution):

<pre> ktutil copy <path to new keytab> /etc/krb5.keytab </pre>

Then run the following to remove the weak encryption keys that Windows insists on including:
<pre>
 ktutil -k /etc/krb5.keytab remove -e descbc-md5
 ktutil -k /etc/krb5.keytab remove -e descbc-crc
</pre>
# Debian Based (Debian, Ubuntu)
## Install Requirements

 <pre>apt-get install libpam-heimdal heimdal-clients libnss-ldapd</pre>

<tt>libnss-ldapd</tt> should ask you about which files to grab from LDAP. Make sure to include group, passwd, and shadow. Others are optional if you want them (but don't yell at me if they break).

Also run the following to add Heimdal kerberos support to GSSAPI:
<pre>apt-get install libsasl2-modules-gssapi-heimdal</pre>

Install <tt>k5start</tt> by downloading the sources from http://www.eyrie.org/~eagle/software/kstart/. For version 4.1, you can download and extract the source with the following:
<pre>
 wget http://archives.eyrie.org/software/kerberos/kstart-4.1.tar.gz
 tar xvzf kstart-4.1.tar.gz
</pre>
Then install <tt>heimdal-dev</tt>. 
<pre>apt-get install heimdal-dev</pre>
Now <tt>cd</tt> into the kstart directory.

### Without AFS Client
Run the following:
<pre>
 ./configure
 make
 make install
</pre>
### With AFS Client
Run the following to configure k5start with AFS support. This should only be done after the AFS client has been installed or <tt>aklog</tt> will not be present.
<pre>
 ./configure --with-aklog=`which aklog` --enable-setpag
 make
 make install
</pre>
## Edit <tt>/etc/krb5.conf</tt>
Add the following block to <tt>/etc/krb5.config</tt>:
<pre>
 [appdefaults]
     forwardable = true
     pam = {
         minimum_uid = 1000
         CIF.ROCHESTER.EDU = {
             ignore_k5login = true
         }
     }
</pre>
## Edit <tt>/etc/ldap/ldap.conf</tt>

Add the following lines:
<pre>
 TLS_CACERT /etc/ssl/certs/cifroot.pem
 sasl_secprops minssf=0,maxssf=0
</pre>
<code>sasl_secprops minssf=0,maxssf=0</code> is necessary for using secure LDAP with Active Directory.

Comment out the following line:
<pre>TLS_CACERT /etc/ssl/certs/ca-certificates.crt</pre>

## Edit <tt>/etc/nslcd.conf</tt>

Add the following lines:
<pre>
 ssl start_tls
 sasl_mech GSSAPI
 sasl_secprops minssf=0,maxssf=0
 krb5_ccname FILE:/tmp/nslcd.tkt
 tls_cacertfile /etc/ssl/certs/cifroot.pem
</pre>
<code>sasl_secprops minssf=0,maxssf=0</code> is necessary for using secure LDAP with Active Directory.

Make sure that the following line is present:
<pre>base OU=People,DC=cif,DC=rochester,DC=edu</pre>

### Allow Only Admin Access
To restrict logins to admins only, add the following:
<pre>
 filter passwd (&(objectClass=user)(memberOf=CN=admins,OU=LinuxGroups,ou=People,DC=cif,DC=rochester,DC=edu))
 map passwd homeDirectory unixHomeDirectory
 filter shadow (&(objectClass=user)(memberOf=CN=admins,OU=LinuxGroups,ou=People,DC=cif,DC=rochester,DC=edu))
</pre>
### Allow All Users Access
If you want to allow all users to log in, add the following (only do this for servers which need to be publicly accessible!):
<pre>
 filter passwd (objectClass=user)
 map passwd homeDirectory unixHomeDirectory
 filter shadow (objectClass=user)
</pre>
### Allow Admins Sudo Permissions
If you would like to allow admin users to have sudo permissions, the following should also be added:
<pre>
 base group OU=LinuxGroups,OU=People,DC=cif,DC=rochester,DC=edu
 filter group (objectClass=Group)
</pre>
Then see **Sudo Permissions for Admins** to complete this step.

## Edit <tt>/etc/init.d/nslcd</tt> (Debian only)
Ensure that <code>K5START_BIN</code> in <tt>/etc/init.d/nslcd</tt> is the path that k5start was installed to (you can check this with <code>which k5start</code>) and add <code>$local_fs $network</code> to the <code>Required-Start</code> and <code>Required-Stop</code> lines.

Please note that updates to <tt>nslcd</tt> may overwrite these changes.

## Edit <tt>/etc/default/nslcd</tt> (Ubuntu only)
Ensure that <code>K5START_BIN</code> in <tt>/etc/default/nslcd</tt> is uncommented and set to the path that k5start was installed to (you can check this with <code>which k5start</code>), and uncomment <code>K5START_START="yes"</code>.

Please note that updates to <tt>nslcd</tt> may overwrite these changes.

## Require users to type their usernames at the lightdm login screen
By default on some operation systems, lightdm will show a drop down menu with the names of users who are on the system. It's better to just show a username and password box so that users know to type their cifID and password. This can be done by editing <tt>/etc/lightdm/lightdm.conf</tt> and adding the following:
<pre>
 greeter-show-manual-login = true
 greeter-hide-users = true
 allow-guest = false
</pre>
## Troubleshooting
### After an update
If kerberized logins have stopped working, one possibility is that <tt>nslcd</tt> was updated and overwrote the changes to the <tt>/etc/init.d/nslcd</tt> or <tt>/etc/default/nslcd</tt> file. Please check to make sure that all required changes in **Edit /etc/init.d/nslcd** and **Edit /etc/default/nslcd** are still present.

### Restarting the service
On a Debian system, you can attempt to restart the LDAP name service daemon.
<pre>sudo service nslcd restart</pre>

### Improper hostname
If logins are still not working, make sure that the fully qualified domain name (FQDN) is the first entry in <tt>/etc/hosts</tt> for <tt>127.0.1.1</tt>. For example:
<pre>127.0.1.1       server.cif.rochester.edu server</pre>

Running <code>hostname</code> should then give <tt>server</tt> and <code>hostname -f</code> should give <tt>server.cif.rochester.edu</tt>, which should remedy the issue. Without the FQDN, kerberos authentication may fail.

## Automated Setup
The [https://github.com/CIF-Rochester/Automation CIF Automation] repository contains a script for automatically configuring a Debian system to support kerberized logins, and can optionally set up an AFS client as well. This script should only be used on systems that have not installed or extensively configured Kerberos and LDAP. It's intended more for fresh installations than veteran servers where it could possibly make unwanted changes to their preexisting configurations.

To use the automated script, run the following commands to pull down the latest copy and run it:
<pre>
 wget https://github.com/CIF-Rochester/Automation/raw/master/kerberize-debian-logins.sh
 chmod +x kerberize-debian-logins.sh
 ./kerberize-debian-logins.sh
 rm kerberize-debian-logins.sh # Optional
</pre>
If something went wrong during the setup process, check this document and update the script if you can.

# Sudo Permissions for Admins
To enable admins logged on through kerberos to act as root, install sudo and add the following line to <tt>/etc/sudoers</tt> by editing the file or running <code>visudo</code>:
<pre>%admins ALL=(ALL) ALL</pre>