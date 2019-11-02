At some point (typically at the end of the school year or just into summer break) you (the tech director) will start receiving emails warning you that one or more of our security certificates are about to expire.  When this happens, you will need to contact University IT (typically Tony Lenzo) about renewing them.  Note that, no matter what anyone at IT may claim, the wildcard cert (`*.cif.rochester.edu`) does **not** cover our base domain name (`cif.rochester.edu`) used by our website.  Also, note that you may need to send IT the original CSR file(s) for the cert(s) you need to be renewed (this is especially necessary if there is confusion over which cert needs to be renewed - the wildcard one needs to be renewed more often than the root one).

## Downloading Renewed Certificates
IT will provide you with the following files:
* `__cif_rochester_edu_cert.cer` and `__cif_rochester_edu_interm.cer` (these are
  the `*.cif.rochester.edu` certificates)
* `cif_rochester_edu_cert.cer` and `cif_rochester_edu_interm.cer` (these are the
  `cif.rochester.edu` certificates.
The emails from IT will have certificates attached in several formats: the ones
you want are "X509 Certificate only, Base64 encoded" (the `cert.cer` files) and
"X509 Intermediates/root only, Base64 encoded" (the `interm.cer` files)

## Updating on the Servers
The servers will need their expiring certificates replaced with the renewed ones.

* Put the `*.cif.rochester.edu` certificates in the following locations on [[dystopia]], [[magi]], [[web1]], and [[wiki]]:
    * `__cif_rochester_edu_cert.cer` → `/etc/ssl/certs/`
    * `__cif_rochester_edu_interm.cer` → `/etc/apache2/ssl.crt/`

* Put the `cif.rochester.edu` certificates in the following locations on
  [[web1]] **only**:
    * `cif_rochester_edu_cert.cer` → `/etc/ssl/certs/`
    * `cif_rochester_edu_interm.cer` → `/etc/ssl/certs/`

## Handling Missing CSR Files
If IT requests the CSR file for a cert, and the previous tech director did not give it to you, you will need to generate a new one (after you slap the offending tech director upside the head).  Instructions are coming soon, but for now, refer to [here](https://www.digicert.com/csr-creation-apache.htm).  Note that you will also need to take the private key file generated along with the CSR and copy it to the appropriate directory (usually `/etc/ssl/private`) on each of the servers that need the cert in question (be sure to adjust the permissions on the key file to match the others in the directory, to prevent security breaches).  You may also need to edit the necessary config files on the servers to point to the new key file if its name has changed.
