## Roles
### Certificate Authority
Infra3 serves as our CA for selfsigned certs for internal use.
#### Cert Requests
Certs can be requested with the command:

<pre>   openssl req -new -nodes -out <server>-req.pem -keyout <server>-key.pem

</pre>This will output a cert req to the req.pem file and the servers private key to the key.pem. 

These requests can then be approved and certificates signed.
#### Signing Certs
A cert request can be approved with the command:

<pre>   openssl ca -out <server>-cert.cer -infiles <server>-req.pem

</pre>which creates a cert based off of the request in the req.pem file.


#### Exporting to windows server
The easiest way to get these certs into Windows server seems to be to have them in the pkcs12 format.
They can be bundeled into this format with the command:

<pre>   openssl pkcs12 -export -out <server>.pfx -inkey <server>-key.pem -in <server>-cert.cer

</pre>This file can then be transferred to the windows server and easily imported.

