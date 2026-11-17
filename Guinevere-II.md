Much of this was taken from the [[guinevere]] page, since the hard drives were copied over.  

We changed around the naming schemes a little bit.  When we change server hardware, but retain the hard drive to which the previous server had, numbers, in roman numerals, are appended to the name, such as has been here.  Internally, these machines still refer to themselves without these numerals, but our documentation, and labels, refer to them with these numerals, and differentiates them as such!  

Guinevere is the login node for the [[Roundtable]] system.  Prior to September 16th, 2026, the hardware was a Dell Precision T1700 (Which, itself, was previously [[Kahn]], a lab machine.  On September 16th, 2026, the hardware changed to a Dell Optiplex 7050, its present iteration, which previously served as [[Galahad]], a node for Roundtable.  

Users are allowed to connect to Guinevere via two protocols, RDP and SSH.  The prior, quite obviously, is a graphical-based connection, primarily to allow for easy file transfers, as well as to allow people to interact with a modern linux environment from any device they may have, albeit with limited command line.  

Users can also connect via http to RDP through the way of apache guacamole

Whenever a user logs in to [[Roundtable]], they log into Guinevere, then run one of three commands `cpu`, `gpu`, or "helpme", depending on which set of servers they wish to connect to.  Consequently, the system is set up for most users to only be able to run those three commands (via rbash).  The only user this is not the case with is "cifadmin". 

The system itself sits next to [[arthur]], an improvement over the previous solution...

## Hardware
Component | Specs
--- | ---
System | Dell Optiplex 7050
CPU | Intel i7-6700 @ 4 GHz
Cores/Threads | 4/8
RAM | 2x8GiB DDR4 (16 GiB)
Storage | 120 GB SSD
IPs | enp3s1f0: $$$.$$$.1.2
IPs | enp0s31f6: ###.###.220.3
GPU | AMD Radeon R7 200 Series
OS | Debian.  

## Some notes about Guinevere
She's a little special, and has quite a bit going on with her.  Performance has significantly improved since the previous iteration, but it is still a tiny bit underpowered.  

## General Setup

A lot of the setup is fairly standard (Being most similar to how we set up our Lab Machines).  Standard cifadmin account (attached to home_local), etc.  

Of note here is that Guinevere must be set up as an ipa client, and have all nfs home directories added to /home.  This can be done with ``ipa-client-install``, and adding the following to the `/etc/fstab` file

```
lal.cif.rochester.edu:/mnt/nfs_share    /home   nfs     rw      0       0
```

Of course, on lal, make sure the share allows for Guinevere's IP address to do this without krb5p.  

You will also need to modify the `/etc/hosts` file to add the following lines, 

```
$$$.$$$.1.100   arthur
$$$.$$$.1.99    merlin
```

## rbash schenaniganry.  
As mentioned before, most users (All outside of cifadmin and root), only have the ability to run three commands, "cpu", "gpu" and "helpme".  All of these commands live in the `/usr/rbin` folder, by convention.  

"cpu" and "gpu" are, in effect, helper scripts, to allow for the user to easily connect to their desired machine (CPU node or GPU node, respectively).  The scripts themselves are not complicated, attempting a kinit, then, upon success, ssh-ing to the proper machine (be it [[Arthur]], or [[Merlin]].  They are both set up to only need a user's password in order to complete their tasks.  

CPU
```
#!/bin/bash

USERNAME="$(/usr/bin/whoami)"
PASSWORD=""
read -s -p "Password: " PASSWORD
while ! printf '%s\n' "$PASSWORD" | /usr/bin/kinit "$USERNAME" >/dev/null 2>&1; do
    printf '\n'
    read -s -p "Password incorrect.  Try again: " PASSWORD
 done
printf '\nConnecting, Please wait . . .'
printf '\nSuccessful!  Have Fun!'
/usr/bin/sshpass -p "$PASSWORD" /usr/bin/ssh $USERNAME@arthur

```

GPU
```
#!/bin/bash

USERNAME="$(/usr/bin/whoami)"
PASSWORD=""
read -s -p "Password: " PASSWORD
while ! printf '%s\n' "$PASSWORD" | /usr/bin/kinit "$USERNAME" >/dev/null 2>&1; do
    printf '\n'
    read -s -p "Password incorrect.  Try again: " PASSWORD
 done
printf '\nConnecting, Please wait . . .'
printf '\nSuccessful!  Have Fun!'
/usr/bin/sshpass -p "$PASSWORD" /usr/bin/ssh $USERNAME@merlin

```

"helpme" is a bit different, being a script describe what [[Roundtable]] is, how it is set up, and how to use it. A copy of it will be attached to this wiki page as soon as it is finished fully.  

### Setup for rbash on Guinevere

This was previously done a different way, but that way is no longer needed.  

To do this the new way, edit `/etc/sssd/sssd.conf` to add a new domain.  
```
[domain/restricted]
id_provider = ipa
ipa_domain = cif.rochester.edu
ipa_server = distress.cif.rochester.edu
ldap_user_search_base = cn=users,cn=accounts,dc=cif,dc=rochester,dc=edu?subtree?(memberOf=cn=admins,cn=groups,cn=accounts,dc=cif,dc=rochester,dc=edu)
override_shell = /bin/bash
```

Also, add the following line under the `[domain/cif.rochester.edu]` section. 
```
override_shell = /bin/rbash
```

Then, edit the `domain=` line under `[sssd]` to say the following: 
```
domains = restricted, cif.rochester.edu
```


## MOTD

As is natural, this is of critical importance!  Guinevere has a custom MOTD message on it, welcoming any user who logs on to the Roundtable network with some Custom ASCII Art!  

To replicate this, edit `/etc/motd` to showcase the following: 
```
    _____                                   
  (, /   )             /)         /)  /)   
    /__ / ___   __   _(/ _/_ _   (/_ //  _ 
 ) /   \_(_)(_(_/ (_(_(_ (__(_(_/_) (/__(/_
(_/                                        

Welcome to Roundtable!  
Brought to you by the Computer Interest Floor                                                         
   ____              _____  
U /"___|    ___     |" ___| 
\| | u     |_"_|   U| |_  u 
 | |/__     | |    \|  _|/  
  \____|  U/| |\u   |_|     
 _// \\.-,_|___|_,-.)(\\,-  
(__)(__)\_)-' '-(_/(__)(_/  


```

Of course, there are also some dynamic things that go on as well, like a message that tells users how much disk space they are using, as well as how to call the help script.  The program that handles the motd display on Debian splits out dynamic things to separate scripts that live in `/etc/update-motd.d`, be they things that need to be in a script, or just a want for colors.  

Of importance here are two things `80-help` and `99-disk-usage`.  

80-help is pretty simple, containing only the following information, 
```
#!bin/bash

# Prints the Help Message for Roundtable
PURPLE="\033[35m"
RESET="\033[0m"
echo -e "If you want help, call the command ${PURPLE}helpme${RESET}\n"
```

99-disk-usage is part of a custom program made to monitor and display the storage each individual user is using.  The way it is set up is... special, to say the least.  At one point in time, user's home directories were encrypted via kerberos to every computer (This is now only true of computers not on one of CIF's subnets (I.e., not behind [[jeorg]] or [[korvax]])).  This system is subject to change, but exists at present.  

```
#!/bin/bash

USER=$(logname 2>/dev/null || echo $USER)
USAGE_FILE="/var/local/home-usage/$USER.txt"

if [ -f "$USAGE_FILE" ]; then
    USAGE=$(cat "$USAGE_FILE")
    echo "Hello $USER! Your home directory is using $USAGE of disk space."
else
    echo "Hello $USER! Home usage information is not available."
fi

```


Sometimes, it is pertinent to alert users of an outage, or to inform them of updates.  For the sake of consistency, this is called `81-error`, and contains the following:

```
#!bin/bash

# Prints the Help Message for Roundtable
PURPLE="\033[32m"
RESET="\033[0m"
echo -e "${PURPLE}Arthur and the knights of the Roundtable have returned, and are more in number!  :)${RESET}\nFeel free to use 'cpu' or 'gpu' as you will!\n"
cifadmin@guinevere:~$ 
```

## Disk Storage Alert system.  
As mentioned before, this system is a tad bit antiquated, but does work.  A more modern system which depends on the data accumulated by the status monitor (Or a quota-based system) may be implemented in the future, but this is what we have now.  It exists in this way for the historical context that user directories used to be encrypted via kerberos in all contexts, something which is no longer the case.  

`/usr/local/sbin/update-home-usage.sh`
```
#!/bin/bash

# Loop over all user home directories
for USERDIR in /home/*; do
    USER=$(basename "$USERDIR")
    
    # Only process if directory exists
    if [ -d "$USERDIR" ]; then
        # Run du as the actual user if possible
        USAGE=$(sudo -u "$USER" du -sh "$USERDIR" 2>/dev/null | awk '{print $1}')
        
        # Save result to a file readable by everyone (or just the user)
        echo "$USAGE" > "/var/local/home-usage/$USER.txt"
        chmod 644 "/var/local/home-usage/$USER.txt"
    fi
done
```

And, of course, we want to run this on a relatively frequent basis (Every five minutes), so add the following to the crontab: 
```
*/5 * * * * /usr/local/sbin/update-home-usage.sh
```

## RDP

As mentioned before, Guinevere can connected to via a graphical interface by way of RDP.  The precise nature of how this is set up on Guinevere.  This is accomplished with the `xrdp` package on Debian.  Install it with the following command: 

```
sudo apt-get install xrdp
```

This is set up pretty standardly (In that nothing is really changed from the default settings), save for cosmetic things.  

Edit `/etc/xrdp/xrdp.ini` to change some things around.  

Namely, the following things differ (I Think), 
```
ls_title=Welcome to Roundtable
ls_title_color=0f0f0f
ls_top_window_bg_color=000000
ls_width=350
ls_height=360
ls_bg_color=0f0f0f
ls_logo_filename=/usr/share/xrdp/cif.bmp
ls_logo_transform=zoom
ls_logo_width=200
ls_logo_height=200
ls_logo_x_pos=75
ls_logo_y_pos=0
```

Of course, make sure a copy of the CIF logo is present in `/usr/share/xrdp/`, saved as `/usr/share/xrdp/cif.bmp`.  

## Guacamole

Setting up Guacamole is... something, for sure.  I followed a guide on it, to set it up, courtesy of the Debian wiki, and Apache's documentation.  I have to set it up for some other servers soon.  When this is done, I'll update the documentation here.  


## Web Hosting!
A website exists to describe what roundtable is, and how to use it.  The website aforementioned is hosted by Guinevere (Since the "Roundtable.cif.rochester.edu" DNS entry points here anyways, it kind of made sense to shove it here).  

The website is hosted by Apache, and the files for this website are stored in `/var/www/html`.  A repository will be posted with these files in it, for redundancy's sake.  

This repository is located at: https://github.com/CIF-Rochester/Roundtable-Website




