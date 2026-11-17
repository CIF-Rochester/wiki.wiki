The container managing the Student Tech Fan Club webring, a webring for student-run technical organizations!  

The directory for the webring is hosted at https://stfc.cif.rochester.edu/
More information, and information on how to join, is hosted at https://stfc.cif.rochester.edu/join

The Source Code is available here, if you desire to look at it: https://github.com/CIF-Rochester/stfc-webring

## Hardware
Component | Specs
--- | ---
System | PowerEdge R620 
CPU | Intel(R) Xeon(R) E5-2680 v2 @ 3.60 GHz
Cores/Threads | (1/1)
RAM | 512 MiB
Storage | 8GB virtual disk.  
IP | br0: $$$.$$$.253.105
OS | Debian 13

## Installation

The installation for this one is fairly straightforward.  It's pretty much a standard container, with one thing in it, the code for the webring.  

The webring code is stored inside of `/webring`.  You should be able to just git clone from that repository if you need.  

If you need to add/remove a site to/from the webring, edit `/webring/sites.txt`.  The format of this file and an example are included below for your convenience.  You should have all of this information.  
```
https://cif.rochester.edu -- cif.rochester.edu -- Computer Interest Floor, University of Rochester

Home URL -- Domain Controlled/Subdirectory Controlled -- Name of Org, School affiliated
```

Then, you can set this to start automatically, via systemd.  (Because Debian isn't based like NetBSD, and doesn't have an rc.conf file : ( )

### on [[eta-vm]]

Make sure mod_proxy and mod_rewrite are enabled on [[eta-vm]].  They should be already, but it's worth a check.  If they're not or you're doing this to another computer...
```
sudo a2enmod proxy proxy_http rewrite
sudo systemctl restart apache2
```

You will need to add a virtualhost to [[eta-vm]], such that the website will be accessible from outside the University.  
I called this webring.conf 

`sudo nano /etc/apache2/sites-enabled/webring.conf `

```
<VirtualHost *:80>
    ServerName stfc.cif.rochester.edu
    ProxyPreserveHost On
    ProxyPass / http://$$$.$$$.253.105:5000/
    ProxyPassReverse / http://$$$.$$$.253.105:5000/
</VirtualHost>
```

and of course, 
```
sudo systemctl restart apache2
```
And, see if you can go to http://stfc.cif.rochester.edu.  

Then if you can, you can enable ssl, and pull a cert: 

```
sudo certbot --apache -d stfc.cif.rochester.edu
```

And, certbot and apache should do the rest for you!  

You should be able to visit http://stfc.cif.rochester.edu now!  

If you want to modify this for another purpose, it should be pretty easy.  As mentioned before, the source is available, and it's pretty simple (Around 100 lines of flask!), though, in all honesty, you probably just want to change the HTML and CSS to suit your needs.  Go for it!  : )

Long live the quirkiness of the internet!  