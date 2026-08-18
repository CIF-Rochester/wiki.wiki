# Important Information to Know
Before starting, please check the [[Network Map]] and ping the IP you plan to use. If both of those check out, the IP should be available. If the IP is free on the [[Network Map]] but responds to a ping, please document your findings.

Working values are as follows:
Item | 220 vLAN | 167 vLAN
--- | --- | ---
IPs | see [[Network Map]] | see [[Network Map]]
Gateway | `***.***.220.250` | `***.***.167.65`
DNS / Name Servers | `***.***.220.29`,`***.***.220.68` | `***.***.167.66`,`***.***.167.67`, `1.1.1.1`, `1.0.0.1`
Subnet Prefix Length | 24 | 27

Item | Internal Network 1 | Internal Network 2 | Internal Network 3 | Internal Network 4
--- | --- | --- | --- | ---
IPs | See [[Network Map]] | See [[Network Map]] | See [[Network Map]] | See [[Network Map]] 
Gateway | `$$$.$$$.1.1` | `$$$.$$$.2.1` | `$$$.$$$.3.1` | `$$$.$$$.4.1`
DNS / Name Servers | `***.***.220.29`,`***.***.220.68` | `***.***.220.29`,`***.***.220.68` | `***.***.220.29`,`***.***.220.68` | `***.***.220.29`,`***.***.220.68`
Subnet Prefix Length | 24 | 24 | 24 | 24


# Linux
Each Linux distro handles where and how to set a static IP a little differently. If the distro you are configuring is not here, it should be fairly straightforward to adapt this guide to your distro of choice. Please add distros to this page should you configure a static IP on a distro not represented here.  We don't tend to use Ubuntu Server anymore, instead preferring Debian, though the information is still kept on this page for convenience.  

## Debian (Nearly All Versions)
During installation, during the DHCP step (or immediately before), you can disconnect the Ethernet port, then select a static IP.  I believe there is another way to do this during installation as well, but we normally do it after it is installed.  

If you have installed Debian with a dynamic address, you can change it after the fact quite easily.  

First things first, check what network interface you are using.  You can do this quite easily with
```ip addr```

Debian, by default, stores things in the `/etc/network/interfaces` file.   You'll see the line for your network, which should look of similar form as follows: 
```
auto INTERFACE
iface INTERFACE inet dhcp
```

To change it to static, fill out the following, with the things in CAPITALS being what you should replace.  
```
auto INTERFACE
iface INTERFACE inet static
    address IP_ADDRESS
    netmask NETMASK
    gateway GATEWAY_IP
    dns-nameservers NAMERSERVER1 NAMESERVER2
```

You will need to install resolvconf, so as to automatically add the nameservers to the proper location.  
```sudo apt-get install resolvconf```
You will have to start and enable the resolvconf service, 
```sudo systemctl enable --now resolvconf```

In order to make your IP change actually go into effect, you can either restart your computer, or restart the networking service.  
```sudo systemctl restart networking```

## Releases with NetworkManager
Sometimes, distributions ship with NetworkManager (Or we have it installed).  Fedora, Rocky Linux, and CentOS come with it installed.  Debian and Arch linux, when as client machines for us, use NetworkManager, for the sake of consistency.  The easiest way to edit the static IPs of these machines is either with a GUI (In KDE/Plasma), or with the `nmtui` command.  I would recommend using the latter, as it is the easiest and most consistent way.  


## Ubuntu 20.04 Server - During Installation

When prompted about networking, use arrow keys to navigate to the ethernet adapter (usually listed above DHCP) and select it. Next select edit IPv4. You should be presented with a pop up that says DHCP. Select the drop down and choose `manual`. This will then provide a pop-up to enter the necessary information for a static IP. The values should be:
Item | 220 vLAN | 167 vLAN
--- | --- | ---
Subnet | `***.***.220.0/24` | `***.***.167.0/27`
Address | the IP | the IP
Gateway | `***.***.220.250` | `***.***.167.65`
Name servers | `***.***.167.66`,`***.***.167.67`, `1.1.1.1`, `1.0.0.1` | `***.***.167.66`,`***.***.167.67`, `1.1.1.1`, `1.0.0.1`
Search Domains | leave blank | leave blank

Select `Save`. The static IP should now be set.

Document the new device on the [[Network Map]] page.

## Ubuntu 20.04 Server - When the OS is already installed

The config file can be found with:
`sudo nano /etc/netplan/00-installer-config.yaml`

Adjust the yaml file to resemble the one below (with the correct IP of course). The name of the ethernet device can vary from computer to computer, it should be correct as is. This is a sample from a VM spun up for a CIF member's CSC210 project.
```
network:
  ethernets:
    enp1s0:
      addresses: [***.***.220.40/24]
      gateway4: ***.***.220.250
      nameservers:
        addresses: [***.***.167.66, ***.***.167.67, 1.1.1.1, 1.0.0.1]
  version: 2
```

Once this is complete, run `sudo netplan apply` in order for the changes to take effect.

Document the new device on the [[Network Map]] page.

# Windows 10/11 and Windows Server (2012, 2016, 2019, 2022)
Open Network & Internet settings (either via search, or right click on the network icon on the taskbar)

Select `Change adapter options`, then right click the network adapter you want to set the static IP for. Click `properties`. Select the line that says `Internet Protocol Version 4 (TCP/IPv4)`. Click on `properties`. 

Select `Use the following IP address` and enter your IP, subnet (`***.***.220.0` or `***.***.167.0`), and gateway (see table at the top of the page). Next, select and fill in the DNS information. This step is optional if the computer is not to be used as a server. 

Click `Ok`. The static IP should now be set.

Document the new device on the [[Network Map]] page.

# MacOS
These instructions are up to date for MacOS Sanoma, though should be easily adaptable for older releases.  

Open the system settings, then navigate to network.  Click on the network connection you would like to use, then click details.  Click on TCP/IP, then click "Configure IPV4".  Click Manual, then enter the IP address you want, and fill out all other relevant information, such as DNS Servers.    