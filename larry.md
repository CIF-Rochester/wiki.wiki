Larry, one of the three stooges, and monitor 2 of the new CIF display system.  It is the cousin to [[Moe]] and [[Curly]], the other two stooges.  They are all mounted to the cage, via a three-monitor mount, attached to a shelf, which is in turn attached to a cage.  All three computers were installed on November 16th, 2026.  

All three of those machines run some form of BSD, though each one is different.  [[Larry]] runs OpenBSD (A fork of NetBSD 1.0, and one of the big three BSD derivatives out there today)  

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
OS | OpenBSD 

## Installation

First and foremost, go through the OpenBSD installer, adding the standard cifadmin account, etc.  

A tip for the OpenBSD installer, Just kind of go through it.  The defaults may be a little bit quirky (Like having 20 million different partitions on one hard drive), but they work for what we're trying to do.  I believe xorg is installed by default as well, which is pretty cool.  You can set the static IP in the installer as well!  

### Configuration of the auto-display

Once OpenBSD is all installed, now we get to the fun part of configuring it!  

We'll need a few packages, namely firefox, openbox, unclutter, and nano.  I believe sudo is already installed on OpenBSD
```
pkg_add firefox openbox unclutter nano
```

On OpenBSD, you shouldn't edit the rc.conf file, so don't worry about that.  A little quirky difference from NetBSD to here, but it works, so I guess why not.  


We want to have a generic user, which is unprivileged, since we're having that user auto-login on a terminal and start X.  
```
useradd -m cifman
```

The autologin has to be done in a different method than in [[Moe]], since we're using a display manager here.  OpenBSD does not like just starting x without one, nor does it like auto-login without one.  

edit `/etc/X11/xenodm/xenodm-config`
```
/etc/X11/xenodm/xenodm-config
```
To add the following line: 
```
DisplayManager*autoLogin: cifman
```

Then, auto-start the display manager
```
rcctl enable xenodm
```


Then, cd into cifman's home directory, to configure what happens when the user is logged in.  
```
cd /home/cifman
```

Then, edit `.profile`.  Note that the tty is C0, not E0 or V0 like it is on NetBSD and FreeBSD.  This doesn't matter, but I'm scared of OpenBSD, so I'm leaving it in the documentation.  If you want to try it without it, be my guest.  
```
nano .profile
```
And add the following to the bottom: 
```
if [ -z "$DISPLAY" ] && [ "$(tty)" = "/dev/ttyC0" ]; then
    exec startx
fi
```

Then, edit (More accurately add) `.xsession`.  Note that this is not xinitrc, since we're using a display manager.  
```
nano .xsession
```

```
#!/bin/sh

xrandr --output HDMI-2 --mode 1920x1080

xset s off
xset s noblank
xset s 0 0
xset +dpms
xset dpms 0 0 0
xset -dpms

openbox &
unclutter -idle 0 -root &

while true; do
    firefox --kiosk --width=1920 --height=1080 "http://monitor.cif.rochester.edu/m2.html"
    sleep 2
done
```

All-in-all, pretty similar to NetBSD, just with some slight differences to keep up with best practice.  


### m2.html

As you might have seen, the way this works is by running firefox in fullscreen mode (Kiosk mode), pulling a website that we host under monitor.cif.rochester.edu.  Namely, m2.html.  From here, all we need do is create m2.html such that it will display properly on a 1920x1080 screen, and autorefresh every 60 seconds.  These are fairly simple to set up, as they are just HTML nonsense.  

As of 11/18/2026, This was showing a status page, to showcase which CIF services were actively up vs down.  This page will be automated in the near future.   




