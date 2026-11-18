Moe, one of the three stooges, and monitor 1 of the new CIF display system.  It is the cousin to [[curly]] and [[larry]], the other two stooges.  They are all mounted to the cage, via a three-monitor mount, attached to a shelf, which is in turn attached to a cage.  All three computers were installed on November 16th, 2026.  

All three of those machines run some form of BSD, though each one is different.  [[Moe]] runs NetBSD (The greatest BSD)  

## Hardware
Component | Specs
--- | ---
System | OptiPlex 7450 AIO
CPU | Intel(R) Core(TM) i7-6700 @ 4.00 GHz
Cores/Threads | 4/8
RAM | 2x8GiB DDR4 (16 GB total)
Storage | 256gb SSD
IPs | ```###.###.220.39```
GPU | Intel Mesa DRI Intel(R) HD Graphics 530 
OS | NetBSD 11.1 

## Installation

First and foremost, go through the NetBSD installer, adding the standard cifadmin account, etc.  

 A tip for the NetBSD install, you can set up a network by way of enabling Binary Packages. I would recommend you do this, as, by default, NetBSD does not ship with a high level package manager (pkgin), instead shipping with pkg_add, which is worse. If you do not do this step, there are a few things you can do (namely, look up how to install pkgin). Inside of this option, the computer will connect to the internet via DHCP. Don't let the connection persist from here in the future, for you will need to set up static IPs.  During this step, pkgin, nano, and sudo were all installed.  

### Configuration of the auto-display

Once NetBSD is all installed, now we get to the fun part of configuring it!  

We'll need a few packages, namely firefox, openbox, and unclutter. If you don't have pkgin, I would recommend getting it.  I would also recommend getting nano, if you did not in the install step.  
```
pkgin update
pkgin install firefox openbox unclutter
```

You should probably update the variables in `/etc/rc.conf`, and add the network configuration stuff, to look like this: 
```
hostname=moe.cif.rochester.edu
ifconfig_wm0="inet ###.###.220.39 netmask 255.255.255.0"
defaultroute="###.###.220.250"

sshd=YES
ntpd=YES
ntpdate=YES
cgd=NO
wscons=YES
dhcpcd=NO
```

We want to have a generic user, which is unprivileged, since we're having that user auto-login on a terminal and start X.  
```
useradd -m cifman
```

Create a new script to assist the autologin.  
```
nano /usr/bin/autologin
```
And add this in
```
#!/bin/sh

tty=/dev/$1
exec /usr/bin/login -f cifman <$tty >$tty 2>$tty
```
Then, make it executable: 
```
chmod +x /usr/bin/autologin
```

Then, edit `/etc/ttys`

```
nano /etc/ttys
```
And change the line for ttyE0 to be this: 
```
ttyE0   "/usr/bin/autologin ttyE0"      wsvt25  on secure
```

Then, cd into cifman's home directory, to configure what happens when the user is logged in.  
```
cd /home/cifman
```

Then, edit `.profile`
```
nano .profile
```
And add the following to the bottom: 
```
if [ -z "$DISPLAY" ] && [ "$(tty)" = "/dev/ttyE0" ]; then
    exec startx
fi
```

Then, edit (More accurately add) `.xinitrc`
```
nano .xinitrc
```

And add this stuff to configur what happens when startx is run by `.profile`.  
```
#!/bin/sh

xrandr --output HDMI2 --mode 1920x1080 --rotate inverted

xset s off
xset s noblank
xset s 0 0
xset +dpms
xset dpms 0 0 0
xset -dpms

openbox &
unclutter -idle 0 -root &

while true; do
    firefox --kiosk --private-window --width=1920 --height=1080 "http://monitor.cif.rochester.edu/m1.html"
    sleep 2
done
```

Honestly, this is a pretty elegant solution.  I pretty much just starts X and displays a webpage upon boot,  Since that's all we need to do, very efficient.  


### m1.html

As you might have seen, the way this works is by running firefox in fullscreen mode (Kiosk mode), pulling a website that we host under monitor.cif.rochester.edu.  Namely, m1.html.  From here, all we need do is create m1.html such that it will display properly on a 1920x1080 screen, and autorefresh every 60 seconds.  These are fairly simple to set up, as they are just HTML nonsense.  

As of 11/18/2026, this was showing the likelihood of Jensen Huang's fourth affair being publicized by December 31st, the likelihood of Jensen Huang to return to Nvidia by December 31st, and the 5 day stock pattern of Nvidia.  We thought it was pretty funny, considering the topical nature of the subject.  



