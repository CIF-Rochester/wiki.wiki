[WebAuth](http://webauth.stanford.edu) acts as a client for authenticating users of a web server via a WebKDC server (for CIF, the WebKDC server resides on [[Magi]]). WebAuth uses Kerberos to authenticate against a WebKDC and can utilize LDAP to obtain user information.

## WebAuth Setup
Install the WebAuth package.
<pre>apt-get install libapache2-webauth #Debian, Ubuntu
</pre>
Documentation for setting up WebAuth can be found with the following commands:
* Debian: <code>zless /usr/share/doc/libapache2-webauth/README.Debian.gz</code>

On Debian, it is recommend to install <tt>ntp</tt> (to keep the server's time in sync with that of our Kerberos server) and <tt>curl</tt> (because WebAuth uses curl).
<pre>apt-get install ntp curl #Debian, Ubuntu
</pre>
### Securing WebAuth
You will need a copy of <tt>cifroot.pem</tt> installed to use secure LDAP. To install it, place a copy in one of these locations:
* Debian/Ubuntu: <tt>/etc/ssl/certs/</tt>

The self-signed certificate file on the WebKDC server should also be copied to the WebAuth client for a secure connection in the event that our wildcard certs are not valid. Copy <tt>/etc/ssl/self-signed/weblogin.pem</tt> from [[Magi]] to the same location on the WebAuth client as <tt>cifroot.pem</tt>.

### WebAuth Principal and Keytab

#### For New Servers
Obtain a Kerberos keytab for the WebAuth client.

This step can be done on [[Labmistress]] by going to Active Directory Users and Computers &rarr; cif.rochester.edu &rarr; Special Users to add a new user with the first and full name <tt><CLIENT_HOSTNAME>-webauth</tt> and logon name <tt>webauth/<CLIENT_HOSTNAME>.cif.rochester.edu</tt>.

Then run the following commands as an administrator from the command line on [[Labmistress]] to create the keytab.

<pre>setspn -S webauth/<CLIENT_HOSTNAME>.cif.rochester.edu <CLIENT_HOSTNAME>-webauth
ktpass-outC:\Users\CIFAdmin\Desktop\<CLIENT_HOSTNAME>-webauth.keytab-princwebauth/<CLIENT_HOSTNAME>.cif.rochester.edu@CIF.ROCHESTER.EDU-mapuser<CLIENT_HOSTNAME>-webauth-pass*-pTypeKRB5_NT_PRINCIPAL-cryptoAll
</pre>
This creates a keytab containing the key in every available encryption type for maximum compatibility.

#### For Existing Servers Being Rebuilt
Copy the existing keytab off of the old server, and use that in the process described below.

The keytab should be located in
<pre>/etc/apache2/keytabs
</pre>on the old server.

#### All Servers Continue Here
The keytab should then be put on the client and symlinked to <tt>/etc/webauth/keytab</tt>. Then make it readable by the web server.

For a Debian/Ubuntu system:
<pre>mkdir /etc/apache2/keytabs #Place the keytab in this directory
ln-s/etc/apache2/keytabs/<webauth-keytab-file>/etc/webauth/keytab
chgrpwww-data/etc/webauth/keytab
chmod640/etc/webauth/keytab
</pre>
### WebAuth Configuration File
First, enable the WebAuth modules for Apache.
<pre>a2enmod authz_user webauth webauthldap #Debian, Ubuntu
</pre>
Edit or create the <tt>webauth</tt> file in the Apache config directory (<tt>/etc/apache2/conf-available/webauth.conf</tt> on Debian and Ubuntu) to be as follows:
<pre>WebAuthLoginURL https://weblogin.cif.rochester.edu/login/
WebAuthWebKdcURLhttps://weblogin.cif.rochester.edu/webkdc-service/
WebAuthWebKdcPrincipalwebkdc/weblogin.cif.rochester.edu@CIF.ROCHESTER.EDU
WebAuthLdapHostlabmistress.cif.rochester.edu
WebAuthLdapPort389
WebAuthLdapBasedc=cif,dc=rochester,dc=edu
WebAuthLdapAuthorizationAttributememberOf
WebAuthKeyringAutoUpdateon
WebAuthKeyringKeyLifetime30d
WebAuthSubjectAuthTypekrb5
WebAuthCredCacheDir/var/lib/webauth/cred_cache

#Thecertificatedeclarationsbelowareonlynecessarywhen
#usingaself-signedcertificate.Onlyturnoffcertificate
#checkingwhendebugging

#Uncommentthislineifavalidcertificateforthisdomainandthewebkdcdomainarenotavailable
#WebAuthWebKdcSSLCertFile/etc/ssl/certs/weblogin.pem

#Uncommenttheselineswhendebugging
#WebAuthLdapDebugon
#WebAuthDebugon
#LogLeveldebug
</pre>
Enable this config with
<pre>a2enconf webauth
</pre>
If the <tt>/var/lib/webauth/cred_cache</tt> directory does not exist, it should be created and made accessible to the web server.

On Debian or Ubuntu:
<pre>mkdir /var/lib/webauth/cred_cache
chownwww-data/var/lib/webauth/cred_cache/
</pre>
### Kerberos
Install Heimdal Kerberos for use with WebAuth. Keep in mind that the <tt>libkrb5-26-heimdal</tt> package for Debian and Ubuntu might be <tt>libkrb5-27-heimdal</tt> or some such in the future.
<pre>apt-get install krb5-config libkrb5-26-heimdal libpam-heimdal heimdal-clients heimdal-kcm #Debian, Ubuntu
</pre>
Configure Kerberos by editing <tt>/etc/krb5.conf</tt>.

Ensure that the value of <tt>default_realm</tt> is <tt>CIF.ROCHESTER.EDU</tt> under <tt>[libdefaults]</tt>

Under <tt>[realms]</tt>, delete all entries and add the following:
<pre>CIF.ROCHESTER.EDU = {
        kdc=kerberos.cif.rochester.edu
        admin_server=kerberos.cif.rochester.edu
}
</pre>
Under <tt>[domain_realm]</tt>, delete all entries and add the following:
<pre>cif.rochester.edu = CIF.ROCHESTER.EDU
.cif.rochester.edu=CIF.ROCHESTER.EDU
</pre>
#### Kerberos Testing
You can verify that Kerberos is working by authenticating as the WebAuth principle.
<pre>kinit -k -t /etc/webauth/keytab webauth/<CLIENT_HOSTNAME>.cif.rochester.edu@CIF.ROCHESTER.EDU
</pre>
### LDAP
Install OpenLDAP. When asked, give an empty password for the admin entry.
<pre>apt-get install slapd #Debian, Ubuntu
</pre>
Install the following to allowing binding to the LDAP server using GSSAPI:
<pre>apt-get install libsasl2-2 libsasl2-modules-gssapi-heimdal libsasl2-modules-ldap #Debian, Ubuntu
</pre>
Install the following (note the configuration info in the section below):
<pre>apt-get install libnss-ldapd nscd #Debian, Ubuntu
</pre>
#### Debian Configurations
##### libnss-ldapd Package Installation
When the <tt>libnss-ldapd</tt> configuration screen comes up, do the following:
* Set the LDAP server URI to <tt>ldap://labmistress.cif.rochester.edu/</tt>
* Set the search base to <tt>OU=People,DC=cif,DC=rochester,DC=edu</tt>
* When asked what to fetch from LDAP, specify at least group, passwd, and shadow.

##### nslcd.conf
Edit <tt>/etc/nslcd.conf</tt>.
* Comment out <code>tls_reqcert never</code> if necessary
* Add the following lines:
<pre>ssl start_tls
sasl_mechGSSAPI
sasl_secpropsminssf=0,maxssf=0
krb5_ccnameFILE:/tmp/nslcd.tkt
tls_cacertfile/etc/ssl/certs/cifroot.pem
</pre>
##### ldap.conf
Edit <tt>/etc/ldap/ldap.conf</tt> and add the following:
<pre>TLS_CACERT     /etc/ssl/certs/cifroot.pem
sasl_secpropsminssf=0,maxssf=0
</pre>
Comment out <code>TLS_CACERT     /etc/ssl/certs/ca-certificates.crt</code>.

##### LDAP Testing
LDAP can be tested by using commands from the <tt>ldap-utils</tt> package.
<pre>apt-get install ldap-utils #Debian, Ubuntu
</pre>
The following can be run to check if secure LDAP lookups work on someone's netID. This should only be done after <tt>kinit</tt>ing as the webauth principle for the web server.

<pre>kinit -k -t /etc/webauth/keytab webauth/<CLIENT_HOSTNAME>.cif.rochester.edu@CIF.ROCHESTER.EDU
</pre>Then run an LDAP search (don't forget to change <tt>THE_NETID</tt>):
<pre>ldapsearch -H ldaps://labmaster.cif.rochester.edu -b 'dc=cif,dc=rochester,dc=edu' '(sAMAccountName=THE_NETID)'