Curly, one of the three stooges, and monitor 3 of the new CIF display system.  It is the cousin to [[Moe]] and [[larry]], the other two stooges.  They are all mounted to the cage, via a three-monitor mount, attached to a shelf, which is in turn attached to a cage.  All three computers were installed on November 16th, 2026.  

All three of those machines run some form of BSD, though each one is different.  [[Curly]] runs FreeBSD (Certainly an BSD of all time)  

Fun fact about FreeBSD.  Sometimes, when you shut it off, the filesystem just... dies.  There is a fix to this, when it happens, down at the bottom of the document.  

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
OS | FreeBSD 15.1 

## Installation

First and foremost, go through the FreeBSD installer, adding the standard cifadmin account, etc.  

A Tip for the FreeBSD install, I believe it lets you set static IPs.  I would recommend you do this.  I did not install this computer, so I cannot give you any tips beyond that.  I hope you never have to deal with FreeBSD again, and instead consider using NetBSD!  : )

### Configuration of the auto-display

Once FreeBSD is all installed, now we get to the "fun" part of configuring it!  

We'll need a few packages, namely firefox, openbox, unclutter, nano, and drm-kmod.  Not on that last one, FreeBSD actually ships *without* any form of video driver, so we need to install one.  "Quirky", for sure.  
```
pkg add firefox openbox unclutter nano drm-kmod
```

Then, enable the correct video driver, 
```
sysrc kld_list+=i915kms
```


In the off-chance that this didn't configure correctly, edit `/etc/rc.conf`
```
nano /etc/rc.conf
```

```
hostname="curly.cif.rochester.edu"
ifconfig_em0="inet ###.###.220.37 netmask 0xffffff00"
defaultrouter="###.###.220.250"
sshd_enable="YES"
ntpd_enable="YES"
moused_nondefault_enable="NO"
# Set dumpdev to "AUTO" to enable crash dumps, "NO" to disable
dumpdev="AUTO"
kld_list="i915kms"

```

We want to have a generic user, which is unprivileged, since we're having that user auto-login on a terminal and start X.  
```
useradd -m cifman
```

Now, this is a completely different method for autologin than from NetBSD and OpenBSD, for... reasons.  

Add a line to `/etc/gettytabs`
```
nano /etc/gettytabs
```

```
cifman:\
    :ht:np:sp#115200:al=cifman:
```

Then, modify `/etc/ttys`
```
nano /etc/ttys
```
Changing the line for ttyv0
```
ttyv0   "/usr/libexec/getty cifman"   xterm   on  secure
```

Just to be sure, kill off a process.  
```
kill -HUP 1
```

Then, cd into cifman's home directory, to configure what happens when the user is logged in.  
```
cd /home/cifman
```

Then, edit `.profile`
```
nano .profile
```
And add the following to the bottom: Note, we can't us exec, because startx will crash.  When this happens, FreeBSD is NOT happy, and the screen WILL flicker aggressively at you.  
```
if [ -z "$DISPLAY" ] && [ "$(tty)" = "/dev/ttyv0" ]; then
    startx > "$HOME/startx.log" 2>&1
fi
```

Then, edit (More accurately add) `.xinitrc`
```
nano .xinitrc
```

And add this stuff to configure what happens when startx is run by `.profile`.  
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
    firefox --kiosk --width=1920 --height=1080 "http://monitor.cif.rochester.edu/m3.html"
    sleep 2
done

```

Then, some FreeBSD specific nonsense that needs to be done: 

Add cifman to the video group, so it can start X  
```
pw groupmod video -m cifman
```

Make sure cifman owns the cifman directory, and everything in it.  
```
chown -R cifman:cifman /home/cifman
```

make sure `.xinitrc` is executable
```
chmod +x /home/cifman/.xinitrc
```

Hopefully, you should be able to restart the computer, and it'll load up m3.html!  



### m3.html

As you might have seen, the way this works is by running firefox in fullscreen mode (Kiosk mode), pulling a website that we host under monitor.cif.rochester.edu.  Namely, m3.html.  From here, all we need do is create m3.html such that it will display properly on a 1920x1080 screen, and autorefresh every 60 seconds.  These are fairly simple to set up, as they are just HTML nonsense.  

As of 11/18/2026, This was showing a static page for people to display relevant information upon.  Again, it's just a static page, set to update every 60 seconds, so it's relatively easy to edit if you know HTML.  

## FreeBSD is stupid and I hate it.  

Word to the wise, use NetBSD.  Don't use FreeBSD.  It's stupid and bad.  Heck, OpenBSD is even better than FreeBSD (But still worse than NetBSD).  : )

Anyways, the second time [[Curly]] was ever shut off (and consequently turned back on), it would not start properly (in that it would not mount the / directory as an rw drive, which consequently forces the computer into single-user mode.  You can, from here, try remounting it, but that won't do you too much good.  You'll probably get the same error I got here.  

I presume you're doing this on Curly, and have the same partitions as mentioned here.  You can always run `gpart show` to show the partitions.  


```
mount -o ro /dev/ada0p2 /
```

```
inode 4: check-hash failed 
Failed to find journal.  Use tunefs to create one
Failed to start journal:22
mount /dev/ada0p2: invalid argument.
```

There is, however a fix, should you so desire to fix it.  

The first step to this fix is walking over to a lab machine, and making a new FreeBSD install disk, with dd.  Instructions on how to do so are on this wiki, as well as on the internet.  You can download images from the FreeBSD website, if you so desire.  The Tiny Mem Stick image is enough for what we are doing.  

Second things second, boot into the USB installer disk, then press the button for booting into single user mode.  Eventually you will have to press enter, and you'll be shown a shell.  

From here, run the following command: 
```
fsck -y /dev/ada0p2
```

It should succeed, and say "The File System Has Been Modified", to which you know you've done good.  

In theory, you should now be able to reboot the machine, and it should start back up, as it used to before FreeBSD decided it no longer needed a root partition...

If this happens again, I swear FreeBSD will taken out back.  
