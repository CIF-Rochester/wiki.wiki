This guide aims to provide a straight forward guide on how to set a Debian-based Lab computer running KDE Plasma.  Further details for each process can be found in their respective pages.  See [[Static IPs]], [[DNS Management]], and [[Setting up an IPA Client]] for more information.

# Installation
 - Install Kubuntu, off of a USB drive. Make sure to give it a fully qualified domain name, and that it has a static IP address, name servers set up, etc.
The network information should be as follows:

Item | 220 vLAN | 167 vLAN
--- | --- | ---
IPs | see [[Network Map]] | see [[Network Map]]
Gateway | `***.***.220.250` | `***.***.167.65`
DNS / Name Servers | `***.***.167.66`,`***.***.167.67`, `1.1.1.1`, `1.0.0.1` | `***.***.167.66`,`***.***.167.67`, `1.1.1.1`, `1.0.0.1`
Subnet Prefix Length | 24 | 27


 - Modify the hostname:
```nano /etc/hosts```
```
127.0.0.1 NAME.cif.rochester.edu NAME
```

# IPA Client and Automount
 - ```sudo apt-get install freeipa-client libpam-krb5 nfs-common autofs```
 - ```ipa-client-install --mkhomedir```
 - ```ipa-client-automount```

 - ```nano /etc/nsswitch.conf``` add this to a line ```automount:  files sss```

# KDE and Permissions
 - Change the theme to Sugar-Candy, the highest rated theme in SDDM.  You can do this in KDE's Settings.
```
nano /usr/share/sddm/themes/sugar-candy/theme.conf
```

Change things to be the following, on a line basis

```
ForceLastUser="false"
ForcePasswordFocus="false"
ForceHideCompletePassword="true"
ForceHideVirtualKeyboardButton="true"

HeaderText="Welcome to CIF!"
```


 - ```nano /etc/polkit-1/rules.d/40-freeipa.rules```
```
polkit.addAdminRule(function(action, subject) {
    return ["unix-group:admins", "unix-group:wheel"];
});
```

 - ```nano /etc/sudoers``` Add to the file
```
%wheel   ALL=(ALL:ALL) ALL
```

 - ```reboot -h now```

Your computer should be set up now connected to FreeIPA, CIF's NFS drive, and the internet!  Congratulations!  : )
