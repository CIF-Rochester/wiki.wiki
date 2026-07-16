[[Debian]] is CIF's Debian Mirror, located at http://debian.cif.rochester.edu.  In Spring 2026, it became pertinent to create a Debian mirror for internal use (We had 30 Debian computers, which were using Binghamton's Debian mirror (http://debian.cs.binghamton.edu), which is rather far away from our location, and would frequently go down when we were trying to update things).  As of Summer 2026, Binghamton stopped their mirror service.  

When we were creating the Debian mirror, we figured it would be a rather fun endeavor to make it public, so CIF members (And indeed anyone in Rochester and beyond) could use our mirror for fast (And hopefully reliable) service.  A request was made in Spring 2026 to add it to Debian's official list of mirrors-- a request we are still waiting to hear back from.  See: https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1130559

To use the mirror on Debian 13, 12, or 11, simply use http://debian.cif.rochester.edu/debian, as you would for any other mirror in your apt sources.list file.  

Prior to July 2026, the upstream mirror for CIF's main Debian mirror (/debian) was debian.csail.mit.edu.  However, they impose a limit of 20 rsync connections at any given time (Which people were frequently "hogging", thereby making our mirror throw many errors, and quickly become out of date).  This was rectified by pulling data from mirrors.lug.mtu.edu instead.  

The hardware our Debian mirror runs on was previously known as [[Black Mesa]].  


## Hardware
Component | Specs
--- | ---
CPU | Intel(R) Xeon(R) CPU E5-2430L v2 @ 2.40GHz
Cores/Threads | 6/12
RAM | 32 GiB
Storage | 8x1TB HDD
RAID | RAID 6 (In theory, 6TB, but in actuality, 5.41TB)
IPs | eno2: `***.***.167.70`
GPU | None
OS | Debian 13
PSU Count | x2

## What do we mirror?
Presently, [[Debian]] mirrors 3 major things /debian, /debian-security, and /ports.  

/debian is the standard Debian archive, currently serving; amd64 (x86_64), i386 (x86), arm64, ppc64el, and riscv64.  Currently, this supports Debian 13, 12, 11, sid, unstable, and things of the like. 

/debian-security is a mirror of the Debian security archive currently serving; amd64 (x86_64), i386 (x86), arm64, ppc64el, and riscv64. Currently, this supports Debian 13, 12, 11, sid, unstable, and things of the like. 

/ports is a mirror of debian ports!  Thus currently serves alpha, hurd-amd64, hurd-i386, hppa, loong64, m68k, ppc64, powerpc, sh4, sparc64, and x32, albeit only on the unstable/sid/experimental/unreleased branch.  We wanted to mess around with some older non-supported architectures, and had some extra space, so said "why not!"  Of note, is that this mirror does not contain debian-debug.  


## Setup on Debian
We use ftpsync for the mirror, under advice from the Debian team, as well as a couple of guides we found.  These mirrors sync four times per day, per the Debian project's recommendations.  All of the mirrored files are stored in /mirror (The mount location of the 5.41TB drive).  This was added to the fstab file to make it persistent across reboots.  Make sure this directory exists.  

First things first, elevate your session to root
```
su -
```
We need to make a new user, to run ftpsync as.  We call this user "archvsync", since that's what a guide used : )
```
adduser --disabled-password archvsync
```
Next, we should make sure permissions and ownership all look right.  
```
chown -R archvsync:archvsync /srv/mirrors
```
Now, su into the new user
```
su - archvsync
```
Now, we need to get ftpsync from Debian.  
```
wget http://ftp-master.debian.org/ftpsync.tar.gz
```
and, unzip the files to it's home directory
```
tar zxfv ftpsync.tar.gz
```
And move some times arounf
```
mv distrib/bin/ .
mv distrib/etc/ .
mkdir log
```

Now, this is kind of where we diverge from what all the guides are doing.  We're mirroring four different things from four different places, which isn't *really* supported by ftpsync.  So, we have a custom script for it, which is *mildly stupid*.  All it does in practice is copy a conf file to the proper place at the proper time, then run ftpsync with the proper conf file.  

Place this into ~/mirror-update.sh 
```
nano mirror-update.sh
```
```
#!/bin/bash

CONF_NAMES=("debian" "debian-security" "ports")
for name in "${CONF_NAMES[@]}"; do
    echo "Syncing /mirror/$name . . . "
    cp /home/archvsync/.config/ftpsync/$name.conf /home/archvsync/.config/ftpsync/ftpsync.conf
    /home/archvsync/bin/ftpsync-cron
done
```
Then, make it executable
```
sudo chmod +x mirror-update.sh
```

Then, we have to copy our conf files to the desired location, which is ~/.config/ftpsync.  The canonical location used to be ~/etc/ftpsync/, but was switched sometime in summer of 2026, for reasons.  /shrug.  

So, for /debian
```
nano ~/.config/ftpsync/debian.conf
```
```
MIRRORNAME=`hostname -f`
TO="/mirror/debian"
INFO_MAINTAINER="CIF Senior Tech Director <cif_seniortechdirector@u.rochester.edu>"
RSYNC_PATH="debian"
RSYNC_HOST=mirrors.lug.mtu.edu
LOGDIR="debian/log"
ARCH_EXCLUDE="alpha armel armhf hppa hurd-i386 ia64 kfreebsd-amd64 kfreebsd-i386 m68k mipsel mips s390 s390x sh sparc powerpc"
```

For /debian-security
```
nano ~/.config/ftpsync/debian-security.conf
```
```
MIRRORNAME=`hostname -f`
TO="/mirror/debian-security"
INFO_MAINTAINER="CIF Senior Tech Director <cif_seniortechdirector@u.rochester.edu>"
RSYNC_PATH="debian-security"
RSYNC_HOST=rsync.security.debian.org
LOGDIR="debian-security/log"
ARCH_EXCLUDE="alpha armel armhf hppa hurd-i386 ia64 kfreebsd-amd64 kfreebsd-i386 m68k mipsel mips s390 s390x sh sparc powerpc"
```

For /ports
```
nano ~/.config/ftpsync/ports.conf
```
```
MIRRORNAME=`hostname -f`
TO="/mirror/ports"
INFO_MAINTAINER="CIF Senior Tech Director <cif_seniortechdirector@u.rochester.edu>"
RSYNC_PATH="debian-ports"
RSYNC_HOST=debian.inf.tu-dresden.de
LOGDIR="ports/log"
EXCLUDE="--exclude=debian-debug*"
ARCH_INCLUDE="amd64 i386 powerpc ppc64 sparc64"
#ARCH_EXCLUDE="alpha armel armhf hppa hurd-i386 ia64 kfreebsd-amd64 kfreebsd-i386 m68k mipsel mips s390 s390x sh sparc powerpc"

```

I'd recommend you download everything before going through with the next step.  It will take *ages* to download everything (You are downloading nearly 3.5TB from all over the world, often as far as Denmark!  This process took a few days for us, so take that as you will.  

Now, you need to set it up as a crontab!  (Namely, so we sync everything up every 6 hours).  
```
crontab -e
```
```
38 * * * * /home/archvsync/mirror-update.sh
```

Now, you get to have apache forward your files to the internet!  
```
sudo apt-get install apache2
```
Then, add a conf file for the mirror, 
```
nano /etc/apache2/sites-enabled/debian.conf
```
```
<VirtualHost *:80>
    ServerName debian.cif.rochester.edu
    ServerAdmin cif_seniortechdirector@u.rochester.edu
    DocumentRoot /mirror
    <Directory /mirror>
        Options +Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
        IndexOptions FancyIndexing HTMLTable FoldersFirst NameWidth=* IconsAreLinks
        HeaderName /autoindex/header.html
        ReadmeName /autoindex/footer.html
    </Directory>

    Alias /autoindex/ "/var/www/autoindex/"

    <Directory "/var/www/autoindex">
        Require all granted
    </Directory>
    EnableSendfile On
    EnableMMAP Off
    Timeout 300
    KeepAlive On
    MaxKeepAliveRequests 100
    KeepAliveTimeout 5
    ErrorLog ${APACHE_LOG_DIR}/debian-mirror-error.log
    CustomLog ${APACHE_LOG_DIR}/debian-mirror-access.log combined
</VirtualHost>
```

Now, our mirror looks a bit... different than others due to some custom styling (we had fun).  To do this, 
```
nano /var/www/autoindex/header.html
```
```
<!DOCTYPE html>
<html>
<head>
<title>COMPUTER INTEREST FLOOR - University of Rochester</title>

<style>
body{
    background:#0f0f0f;
    color:white;
    font-family:"Courier New", monospace;
}

h1 a {
    color:#009600;
}

a{
    color:#FFD82B;
}
p{
    color:#FFD82B:
}


h1{
    margin-bottom:5px;
}

table {
    color:white;
}

th {
    color:#009600;
    font-weight:bold;
}

hr {
    border-color:#009600;
}


td a {
    color: #FFD82B;
}

th a {
    color: white;
    text-decoration: none;
}

th a:hover {
    color: #00cc00;
}




</style>

</head>

<body>

<h1 style="color:#009600;"><a href=https://cif.rochester.edu>COMPUTER INTEREST FLOOR</a></h1>
<p>University of Rochester</p>

<p id="time"></p>

<script>
document.getElementById("time").innerText =
    new Date().toLocaleString();
</script>
```
And, the footer, 
```
nano /var/www/autoindex/footer.html
```
```
<table>
  <tr>
    <th><img style="width:100px" src="https://cif.rochester.edu/wp-content/uploads/2025/11/ciflogo1.png" alt="Computer Interest Logo (CIF)"></th>
    <th><p>&nbsp;&nbsp;&nbsp;&nbsp;</p></th>

    <th> <img style="width:50px" src="https://cif.rochester.edu/wp-content/uploads/2026/03/white_debian-scaled.png"></th>
    <th><p>&nbsp;&nbsp;&nbsp;&nbsp;</p></th>

    <th><img style="width:200px" src="https://brand.rochester.edu/wp-content/uploads/2025/09/primary_horizontal_knockout.png" alt="The University of Rochester (URochester)"></th>
  </tr>
</table>

</body>


</html>
```





## Setup on Ward
Due to some IT restrictions, ports 80 and 443 are only open on `***.***.167.68` & `***.***.167.69`, [[Zeta]] and [[Ward]] respectively.  
We have Debian go through [[Ward]], through port 80.  The process for doing so is quite easy!  
```
nano /etc/apache2/sites-enabled/debian.conf
```
```
<VirtualHost *:80>
    ServerName debian.cif.rochester.edu
    ProxyPreserveHost On
    ProxyPass / http://***.***.167.70:80/
    ProxyPassReverse / http://***.***.167.70:80/
</VirtualHost>
```
All this does is forward all requests for debian.cif.rochester.edu on 69 to 70.  

Consequently, the A record that exists in [[Distress]] for [[Debian]] must point to `***.***.167.69`.  




## Old Stuff: 

At one point in time, we experimented with mirroring the Debian Archive (For things prior to Debian 11).  As of Spring 2026, it was decided that we simply did not have the resources to host any part of this archive, so the experiments were ended.  The following paragraph is included FOR HISTORICAL REASONS ONLY.  

/archive is a partial mirror of the debian archive, going all the way back to 0.93R6.  It supports amd64 (x86_64), i386 (x86), arm64, armhf, armel, mips64el, mipsel, mips, powerpc, ppc64el, and riscv64.  We did not intend to have so many, but we made a wee bit of a mistake, and kind of just went with it.  We do not include debian_debug in this mirror.  

A config file For /archive.  Note, as of Summer 2026, this is no longer necessary.  Do not include this file in a production server, unless you have a lot of spare storage to mess around with.  
```
nano ~/etc/ftpsync/archive.conf
```
```
MIRRORNAME=`hostname -f`
TO="/mirror/archive"
RSYNC_PATH="debian-archive"
RSYNC_HOST=rsync.archive.debian.org
LOGDIR="${BASEDIR}/log"
EXCLUDE="--exclude=debian-debug*"
ARCH_EXCLUDE="alpha arm armel armhf hppa hurd-i386 ia64 kfreebsd-amd64 kfreebsd-i386 m68k mipsel mips powerpc s390 s390x sh sparc"
```







