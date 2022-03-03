# Important Information to Know
Before starting, please check the [[Network Map]] and ping the IP you plan to use. If both of those check out, the IP should be available. If the IP is free on the [[Network Map]] but responds to a ping, please document your findings.

Working values are as follows:
Item | 220 vLAN | 167 vLAN
--- | --- | ---
IPs | see [[Network Map]] | see [[Network Map]]
Gateway | `***.***.220.250` | `***.***.167.65`
DNS / Name Servers | `***.***.167.66`,`***.***.167.67`, `1.1.1.1`, `1.0.0.1` | `***.***.167.66`,`***.***.167.67`, `1.1.1.1`, `1.0.0.1`
Subnet Prefix Length | 24 | 27

# Linux
Each Linux distro handles where and how to set a static IP a little differently. If the distro you are configuring is not here, it should be fairly straightforward to adapt this guide to your distro of choice. Please add distros to this page should you configure a static IP on a distro not represented here.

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

# Windows 10/11 and Windows Server (2016, 2019, 2022)
Open Network & Internet settings (either via search, or right click on the network icon on the taskbar)

Select `Change adapter options`, then right click the network adapter you want to set the static IP for. Click `properties`. Select the line that says `Internet Protocol Version 4 (TCP/IPv4)`. Click on `properties`. 

Select `Use the following IP address` and enter your IP, subnet (`***.***.220.0` or `***.***.167.0`), and gateway (see table at the top of the page). Next, select and fill in the DNS information. This step is optional if the computer is not to be used as a server. 

Click `Ok`. The static IP should now be set.

Document the new device on the [[Network Map]] page.