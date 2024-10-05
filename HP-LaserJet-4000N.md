The HP LaserJet 4000N was the printer that sat on the left side of the lab, below the air conditioner. It has now been **decommissioned**. It was picked up from [Bargain Basement](https://github.com/CIF-Rochester/wiki/wiki/Bargain-Basement-(E-Waste)) in December 2016 by Ben Ackerman. It replaced the [[Brother HL-5250DN]] (the "gray printer"), which had started acting up.

## Configuration
### Using the Menus
The menu system can be navigated by doing the following:
* Move between menus using the Menu left/right buttons
* When the menu you want is displayed, scroll through its options using the Item left/right buttons
* When you reach the option you want, adjust it with the Value +/- buttons, then **press Select to store the new value** (a * appears when it's saved)
* When you're done, use the Menu left/right buttons to scroll back to the Ready screen
### Network
The network settings are in the "EIO 2 JETDIRECT MENU" on the printer's control panel. The IP address fields are presented as 4 different options per field, one for each octet of the address (for instance, to enter "192.168.1.12", you would set "IP BYTE 1" to 192, "IP BYTE 2" to 168, etc.). Go into this menu and set the following (**remember to press Select to save your entry before moving to the next item!**):
* CFG NETWORK: YES (this reveals the other settings)
* TCP/IP: ON, all other protocols: OFF
* CFG TCP/IP: YES (again, reveals more settings)
* BOOTP: NO
* IP: 192.168.1.12 (set as 4 separate bytes as described above)
* SM (subnet mask): 255.255.255.0 (again, 4 separate bytes in 4 separate values)
* LG: 0.0.0.0 (not used)
* GW (gateway): 192.168.1.1 (same deal, 4 bytes)
* TIMEOUT: (leave at default)