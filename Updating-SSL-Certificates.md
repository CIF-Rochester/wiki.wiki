At some point (typically at the end of the school year or just into summer break) you (the tech director) will start receiving emails warning you that one or more of our security certificates are about to expire.  When this happens, you will need to contact University IT (typically Tony Lenzo) about renewing them.  Note that, no matter what anyone at IT may claim, the wildcard cert (*.cif.rochester.edu) does **not** cover our base domain name (cif.rochester.edu) used by our website.  Also, note that you may need to send IT the original CSR file(s) for the cert(s) you need to be renewed (this is especially necessary if there is confusion over which cert needs to be renewed - the wildcard one needs to be renewed more often than the root one).

## Downloading Renewed Certificates
Once the certificates are renewed, you will receive an email with download links in different formats. You will want to download "X509 Certificate only, Base64 encoded" (<tt>__cif_rochester_edu_cert.cer</tt>) and "X509 Intermediates/root only, Base64 encoded" (<tt>__cif_rochester_edu_interm.cer</tt>).

## Updating on the Servers
The servers will need their expiring certificates replaced with the renewed ones. Here's a list of which servers use these certificates and where they need to be placed:

* [[dystopia]], [[magi]], [[web1]], and [[wiki]]
    * __cif_rochester_edu_cert.cer &rarr; /etc/ssl/certs/
    * __cif_rochester_edu_interm.cer &rarr;/etc/apache2/ssl.crt/

* [[web1]]
    * cif_rochester_edu_cert.cer &rarr; /etc/ssl/certs/
    * cif_rochester_edu_interm.cer &rarr;/etc/ssl/certs/

## Handling Missing CSR Files
If IT requests the CSR file for a cert, and the previous tech director did not give it to you, you will need to generate a new one (after you slap the offending tech director upside the head).  Instructions are coming soon, but for now, refer to [here](https://www.digicert.com/csr-creation-apache.htm).  Note that you will also need to take the private key file generated along with the CSR and copy it to the appropriate directory (usually <tt>/etc/ssl/private</tt>) on each of the servers that need the cert in question (be sure to adjust the permissions on the key file to match the others in the directory, to prevent security breaches).  You may also need to edit the necessary config files on the servers to point to the new key file if its name has changed.
