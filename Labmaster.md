Labmaster is a Windows-based server currently running Server 2012 R2. It performs backup for the services on [[Labmistress]] such as LDAP, authoritative nameserver, WSUS for lab machines, and Kerberos.

## Maintenance
Approval for WSUS should be done on a routine

## Adding Keytabs
In order to get a server to get access to LDAP and other services that use Kerberos authentication, you should set up a special user and a keytab for that user, which will have the needed permissions.

To start, go into labmaster's Server manager, go to Roles->Active Directory Domain Services->Active Directory Users and Computers->cif.rochester.edu->Special Users. In this folder, create a new user. In this example, the user will be phone-number-finder, and the server name will be fireball. Add a user with this username and password into the Special Users directory, and set its password to not be changeable and never to expire. Then, in a command prompt with administrative rights, enter the following to link the account to a service and computer:

<pre>
ktpass -out phone-number-finder.keytab -princ calling/fireball.cif.rochester.edu@CIF.ROCHESTER.EDU -mapuser CIF\phone-number-finder -pass <password>
</pre>

Note that calling is the service provided, and <password> should be set based on the password documentation that each Tech Director should have.

After this, go in to whatever folders you want this user to have access to (e.g. People), right click->properties->security, add your user, and edit it to have the appropriate permissions (note you should go to advanced, and add permissions to various children).