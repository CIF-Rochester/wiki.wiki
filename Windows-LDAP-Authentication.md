# THIS PAGE IS NOT UP TO DATE.  
A New Windows Authentication page will be made to document how we do it now. 

# As this page was : ) 

To authenticate IPA users on Windows machines, we use [pGina.fork](http://mutonufoai.github.io/pgina/index.html). This runs locally on each Windows device and communicates with [[Citadel]] through LDAP.

## Configuration

To edit pGina configuration, log on to the Windows machine as an administrator, open pGina, and navigate to "Plugin Selection".

## pGina plugins

We have the LocalMachine and LDAP plugins enabled. The LocalMachine plugin allows local accounts, the LDAP plugin communicates with the IPA server.

One critical configuration step for this is that the LDAP plugin **must** run LocalMachine in the Gateway phase (following directions from the [LDAP plugin user's guide](http://mutonufoai.github.io/pgina/documentation/plugins/ldap.html#gateway_options)).

## LocalMachine Configuration

Enabled for `Authentication` and `Gateway`.

TODO: [LDAP plugin user's guide](http://mutonufoai.github.io/pgina/documentation/plugins/ldap.html#gateway_options) says to enable `Remove account and profile after logout` and/or `Scramble password after logout` to make sure groups for LDAP users stay synchronized with the IPA server.

## LDAP Configuration

Enabled for `Authentication`, `Authorization`, and `Gateway`.

- Host: `citadel.cif.rochester.edu`
- Check `bind with user credentials instead of anonymously`
- Search DN: `uid=pgina,cn=users,cn=accounts,dc=cif,dc=rochester,dc=edu`
- Search Password: `<redacted>`

Be sure to also specify the certificate path.  Both the password and certificate can be found on previous window devices

### Authentication

#### Bind

- User DN Pattern: `uid=%u,cn=users,cn=accounts,dc=cif,dc=rochester,dc=edu`

#### Attribute converter

- Windows `Fullname` from LDAP `displayName`
- Windows `Email` from LDAP `mail`

### Authorization

- Default: `Allow`
- Check `Deny when LDAP authentication fails`
- Uncheck `Allow when server is unreachable`

### Gateway

This section adds users in the `admins` and `trust admins` user groups on [[Citadel]] to the local Administrator group.

```
If "(&(member=*uid=%u*))" level Base in "cn=admins,cn=groups,cn=accounts,dc=cif,dc=rochester,dc=edu" add to "Administrators"
If "(&(member=*uid=%u*))" level Base in "cn=trust admins,cn=groups,cn=accounts,dc=cif,dc=rochester,dc=edu" add to "Administrators"
```
