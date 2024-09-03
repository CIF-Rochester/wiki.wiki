# Preface
Pterodactyl is a web panel allowing for easy management of game servers. It is however, not easy to setup. This page will go over all the set-up steps for a Fedora 39 Server. Our current pterodactyl host is a VM on normandy name of "armstrong", it is not on the DMZ and is therefore only accessible via the university network. This tutorial will assume that you are using a VM.

You must be a SysAdmin or higher to be able to fully follow this wiki.

# Setting up the VM

First, you must have a VM fully configured to accept connections. Here's how to create one.

1. [Connect to normandy.cif.rochester.edu](https://github.com/CIF-Rochester/wiki/wiki/Normandy#managing-vms) using your operating system's remote computer access application.
2. Run the command `virt-manager`. Running with sudo may be necessary and will almost always throw an error "cannot open display", it is fixable but I have since then lost the relevant thread, if you find it please update the wiki.
3. Hopefully virt manager has now opened. In the "File" menu select "New Virtual Machine".
4. Make sure the option "Local install media" is selected" and click "Forward".
5. Select your ISO file and click forward again.
6. Set the memory and CPU amount. You can change this later.
7. Set the disk space. You can change this later.
8. Make sure to give a unique name to the server, it will also be the server's hostname. I recommend keeping names lowercase so that you don't lose your mind when you forget to capitalize something one time. DO NOT PRESS FINISH YET!
9. Did you press finish? If you did you'll just have to edit the VM settings. Anyways, assuming you didn't click finish, click the network selection drop-down. For MZ (university only) access select eno1: macvtap. For DMZ (worldwide) select enp7s0: macvtap. Do be warned that you will need to request University Vulnerability Management to open ports on a DMZ server, I promise you that it is a long and arduous process. 
10. Click finish.

The VM should now show up in the list and instantly start up.

# Setting up Fedora

Once fedora server downloads and installs you'll be greeted with a setup menu.

1. Set the language to English (United States) if its isn't already. Continue.
2. Click the Installation Destination icon and then press Done in the top left corner (if you don't do this you can't install)
3. Click the Root Account icon, enable it. Make sure you give it a secure password and allow SSH login for convenience of access.test.
4. Press the continue button on the main page, wait for setup and reboot.
5. Once the system reboots you'll be asked for root login. As this point you are soon going to be doomed to the eternal command line adventure. Good luck.

# Setting the hostname and Static IPs.
First, [check out this page for information on CIF's IP management](https://github.com/CIF-Rochester/wiki/wiki/Static-IPs) don't run any commands yet, I'll tell you what to do here.

Second, visit the [Network Map Page](https://github.com/CIF-Rochester/wiki/wiki/Network-Map) and select a static IP. Your IP should not already be used. As a reference armstrong's IP is "128.151.220.111", where 220 is the MZ and 111 is the unique identifier.

### Part 1: Citadel
[Citadel](https://citadel.cif.rochester.edu/ipa/ui/#/e/user/search) manages CIF network architecture. You must follow these instructions to make your server able to use hostnames and static ips.

1. Log in with your CIF username and password.
2. Go to "Network Services". In the DNS drop-down select "DNS Zones"
3. Select your respective MZ/DMZ IP (167 for DMZ, 220 for MZ)
4. Click add. Set the record type to PTR and the hostname to <VM_NAME>.cif.rochester.edu. Set the name to the server's future static IP last three digits Click Add.
5. Return to the DNS Zones page, click the "cif.rochester.edu" entry.
6. Click "Add". The entry type should be "A". The name should be your server's name. The IP is your server's future static IP.

You're done with citadel for now!

### Part 2: Setting the Static IP.

First of all, I recommend sshing into your server instead of accessing it through the normandy virt-manager. This may be impossible if your server is on the DMZ, vuln management blocks port 22 by default, breaking SSH!

1. run `dnf install NetworkManager-tui -y` for convenient net editting. Wait for install.
2. run `nmtui`, this gui is controlled with the arrow keys. Select "Edit a Connection". Select the relevant connection (likely only one)
3. Move down the the IPv4 Configuration's "Automatic" field, press enter to open a drop down. Change it to manual. Go right to the show button and press enter.
4. Add your static IP to the addresses list.
5. In the gateway, add your relevant gateway (128.151.220.250 for MZ, 128.151.167.65 for DMZ)
6. In DNS servers add 1.1.1.1, 1.0.0.1, 128.151.167.66, and 128.151.167.67.
7. Press the OK button, Press the back button. Press the set system hostname button. Set the hostname to the same name you gave the IP on citadel. Press OK. Press OK.

Your static IP and hostname is now set!

# Setting Up Pterodactyl

First let me explain everything Pterodactyl needs to work.

1. A webserver pointing to the panel instance.
2. A mysql server in the backend.
3. A node server running Wings.
4. A large number of dependencies.
5. Lots of patience.

Fortunately for you, all the steps you need to do are conveniently listed on their website! Let's get started!

## Part 0: SSL Certs
For those of you doing a server on the DMZ, bless your heart, you do have one massive advantage: You can actually use a real Cert authority! Yay! [Follow this tutorial to get your certs set up](https://pterodactyl.io/tutorials/creating_ssl_certificates.html)

For those of you not dealing with Vuln Man, you'll have to make your own certs. Web browsers won't like this, but thankfully you can just make your browser think the cert is fine (which it is)

ALWAYS USE SSL!!! It will make your life easier by preventing some bugs!

### Part 0.5 Making your own SSL Certs.

This is not mentioned at all anywhere in Pterodactyl docs. You're welcome. First, run 
```sh
mkdir /var/www/pterodactyl/keys
cd /var/www/pterodactyl/keys
```

### Part 1: The Web panel.
[Follow all the instructions listed here](https://pterodactyl.io/community/installation-guides/panel/centos8.html) You should follow the hyperlink to the [official Panel installation documentation](https://pterodactyl.io/panel/1.0/getting_started.html#download-files)

When this step is completed.

