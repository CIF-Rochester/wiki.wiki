Steve is the lab's access point for devices that require wireless network access, mainly the VR headsets.

## Info
|   |   |
|---|---|
Model | Verizon ASK-NCM1100
Bands | 2.4, 5, 6ghz
Ports | 2 2.5g ethernet ports

## Accessing
Steve can be accessed only by devices on the ###.###.2 subnet (lab machines) and can be accessed by either putting in its IP address into a web browser or going to mynetworksettings.com

## Current Setup
Steve is setup to only be an access point, DHCP is disabled. The main network and IoT network are enabled, with the main network intended for devices like VR headsets or other lab devices, and the IoT network functioning as a guest network (note that you shouldn't try using the actual built in guest network function as it works differently and will not have network access).
Currently the main network is setup as dual-band 2.4 and 5ghz, since at this point in time we have no devices that could take advantage of 6ghz.

## Setting it up from scratch
This thing has been shockingly compliant, however should it choose to revolt setting it up again is quite simple.
* Reset Steve by holding down the pin-hole button on the back (not the larger WPS button)
* Connect directly to the ethernet port via a laptop or other device and enter 192.168.1.1 or mynetworksettings.com
* Change settings as needed, make sure to go into the "advanced" section

### Note about changing IPs
One quirk of this router is it seems it won't let you change the IP off of 192.168.1.x since even if DHCP is off it will complain that the routers subnet ID (the third number in the IP address) differs from the DHCP one, but won't let you change it the other way either. This can be solved by changing the subnet mask temporarily to 255.255.0.0, changing both to use the new subnet and then changing the subnet mask back to 255.255.255.0.