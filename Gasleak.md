Gasleak was CIF's mailserver, replacing the slowly dying [[It handled our incoming mail to addresses like techdirector@cif.rochester.edu, as well as outgoing mail to lists like help@cif.rochester.edu. It has the permanent IP address of `###.###.220.27`. It is hosted as a jail on [[Sunstorm]](infra3]].).

Gasleak has since been replaced by [[Data]].

## Setup
First, follow jail setup on [[sunstorm]]

In order to get ldap usernames to forward correctly, put the following in /etc/portage/package.use:
<pre>
mail-mta/postfix        ldap
</pre>
Now, let's get mailman first. This is the list manager for lists like help@cif.rochester.edu
<pre>
emerge mailman
</pre>
As suggested, add "-D MAILMAN" to the options in /etc/conf.d/apache2

Now, get our actual mailserver
<pre>
emerge postfix
</pre>
Edit the /etc/mail/aliases file and add the following CIF specifics:
<pre>
chair:     <chair's NetID>
techdirector:  <NetIDs, delimited by comma>
root:      techdirector
redmine:    techdirector
apache:     techdirector
</pre>
Note that you may want to expand this list if you want to have more things forwarded to techdirector.

Add the following to the bottom of /etc/mailman/mm_cfg.py
<pre>
DEFAULT_EMAIL_HOST="lists.cif.rochester.edu"
DEFAULT_URL_HOST="lists.cif.rochester.edu"
DEFAULT_URL_PATTERN="https://%s/mailman"
MTA='Postfix'
</pre>
Change the following variables in /etc/postfix/main.cf
<pre>
default_privs = mailman
myhostname = gasleak.cif.rochester.edu
mydomain = cif.rochester.edu
mydestination = pcre:/etc/postfix/mydestinations

alias_maps = hash:/etc/mail/aliases, hash:/var/lib/mailman/data/aliases, ldap:/etc/postfix/ldap-aliases.cf
alias_database = hash:/etc/mail/aliases

biff = no
smtpd_client_restrictions = reject_rbl_client sbl.spamhaus.org, reject_rbl_client cbl.abuseat.org, reject_rbl_client dul.dnsbl.sorbs.net
</pre>
Create the file /etc/postfix/mydestinations, and put the following in:
<pre>
/localhost/                     ACCEPT
/cif\.rochester\.edu/           ACCEPT
/.* \.cif\.rochester\.edu/      ACCEPT
</pre>
Now, create the file /etc/postfix/ldap-aliases.cf, and add the following
<pre>
server_host=ldap://labmaster.cif.rochester.edu/
search_base=ou=People,dc=cif,dc=rochester,dc=edu
query_filter=(sAMAccountName=%u)
result_attribute=mail
scope=one
bind=yes
bind_dn=cn=nis,cn=Users,dc=cif,dc=rochester,dc=edu
bind_pw=<password for [[nis user]]>
version=3
start_tls=yes
tls_ca_cert_dir=/etc/ssl/certs
</pre>
Now, rebuild your list of aliases
<pre>
newaliases
</pre>
You'll need to create the mailman list first for some reason
<pre>
/usr/lib/mailman/bin/newlist mailman
</pre>
Create the other lists you want in the same manner

Have important things run on startup
<pre>
rc-update add postfix default
rc-update add mailman default
rc-update add apache2 default
</pre>
Now, restart the jail, and it should be ready.

To actually make this work, go into labmaster and set some stuff up.

First, go to the cif.rochester.edu domain. You'll need to redirect mail.cif.rochester.edu to your new server, and note the MX entry should point there. Then, you'll need to put the server's IP in the TXT entry for cif.rochester.edu. The current string is <code>v=spf1 mx a ?include:_spf.google.com ip4:###.###.220.27 -all</code>, you'll want to replace that IP with whatever is sending the mail.

Now, go to the lists.cif.rochester.edu domain, and set the HOST to your new IP address, and change the TXT record as above.

Be warned, these changes may take a while to propagate, so you may not get emails coming to the new IP for a day or so.

At this point, you'll likely want to head over to https://lists.cif.rochester.edu/mailman/admin/ to actually add members to your lists.

Send a test email and watch the output of /var/log/maillog for debugging. Note that you will see a TON of spam go by that gets blocked out.
## Maintenance
When you want to add new users to a list, or do any other kind of normal administration, do it through the web interface at https://lists.cif.rochester.edu/mailman/admin/
## TODOs
* Get good certs for the https domain
* When we do get good certs, see if we can switch all mail and all http to use ssl