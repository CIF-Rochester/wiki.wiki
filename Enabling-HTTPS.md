HTTPS allows data to be transferred securely over the internet. Very few of CIF's online resources don't need this enabled, because we respect the security and privacy of our users.

## Files You Will Need
You will need to copy over the following files from a preexisting server ([[web1]] or should have them).
* <tt>__cif_rochester_edu_cert.cer</tt>
* <tt>private_key.pem</tt>

## Enabling HTTPS on Debian/Ubuntu
### Debian File Locations
* <tt>cif_rochester_edu.cer</tt> &rarr; <tt>/etc/ssl/certs/</tt> ([[web1]] only)
* <tt>cif_rochester_edu_interm.cer</tt> &rarr; <tt>/etc/ssl/certs/</tt> ([[web1]] only)
* <tt>__cif_rochester_edu_cert.cer</tt> &rarr; <tt>/etc/ssl/certs/</tt>
* <tt>private_key.pem</tt> &rarr; <tt>/etc/ssl/private/</tt>

### Debian/Ubuntu Default Virtualhost
Configure the server to always use SSL by changing <tt>/etc/apache2/sites-available/000-default.conf</tt> (or just <tt>default</tt> on older systems) to the following:
<code><pre><VirtualHost *:80>
	ServerName cif.rochester.edu
	DocumentRoot /var/www/main/
	Redirect permanent / https://cif.rochester.edu/
</VirtualHost></pre></code>

Please be sure that the <code>ServerName</code>, <code>DocumentRoot</code>, and <code>Redirect</code> lines are correct for the server you are enabling HTTPS on.

### Debian/Ubuntu SSL Virtualhost
Ensure that the Apache SSL module is enabled by running <code>a2enmod ssl</code>. Then place the certificates into the locations listed above. Configure the SSL virtualhost by editing <tt>/etc/apache2/sites-available/default-ssl.conf</tt> (or <tt>default-ssl</tt> without the <tt>.conf</tt> on older systems):

Set <tt>DocumentRoot</tt> to <tt>/var/www/main/</tt>.

Change the default snakeoil configuration lines
<code><pre>
  SSLCertificateFile    /etc/ssl/certs/ssl-cert-snakeoil.pem  
  SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
</pre></code>
to use our own certificates
<code><pre>
  SSLCertificateFile    /etc/ssl/certs/__cif_rochester_edu_cert.cer
  SSLCertificateKeyFile /etc/ssl/private/private_key.pem
</code></pre>

For [[web1]], <tt>SSLCertificateFile</tt> should be <tt>/etc/ssl/certs/cif_rochester_edu.cer</tt>
For [[web1]], you will also need to set <tt>SSLCertificateChainFile</tt> to <tt>/etc/ssl/certs/cif_rochester_edu_interm.cer</tt>

Ensure that the updated SSL virtualhost is enabled by running <code>a2ensite default-ssl</code>.