Here are instructions for how to accomplish various lab maintenance tasks using the FOG image server ([[Lucifer]]).



# Registering a Computer

Before a computer can be managed with FOG, it must be "registered", or added to FOG's database.  The best way to do this is with FOG's "Full Inventory" function, which is accessed from FOG's PXE boot menu.



## BIOS Setup

First, you'll need to configure the computer for PXE booting.  Boot into BIOS setup, navigate to the boot sequence configuration, and set the NIC (or "Network Boot", or something similar) to be the first boot device (above the HDD).  (Setting it first allows FOG to remotely cause the computer to boot via PXE.  If a computer PXE boots and FOG doesn't find an action that needs to be taken, it will tell the BIOS to move on to the next boot device.)  If you don't see the NIC available as a boot option, check that PXE booting isn't disabled elsewhere in the BIOS.



While you're at it, also check that Wake On LAN is enabled.  Enabling it allows FOG to automatically start up the computer when it needs to complete a task.



## Running the Inventory

Once you have the BIOS configured right, save your settings.  When the computer reboots, it should begin searching for a PXE boot server.  Eventually, it will find the FOG server and begin booting from it.  Watch the prompts on the screen closely.  When you see "Booting... (press Escape for menu)" at the bottom of the screen, quickly press Escape (you only have about a second or two to hit it, and hitting it too soon will cancel the PXE boot).  If you got it right, you should see a prompt for a username and password.  Enter the credentials for the FOG web GUI (use Tab to switch fields and Enter to submit).  You should then see a menu with several different boot options.  Choose "Perform Full Host Registration and Inventory".  Once the FOG mini-OS loads, enter the information it prompts you for.

* Set the hostname to "CIF-<name>", where <name> is whatever you want the computer's name to be (Exdeath, Ultimacia, BlackBox, etc.).

* The "Primary User" probably doesn't matter, but we've been setting it to "CIF Admin"

* When asked what image you want to associate with the machine, select the one corresponding to the OS you want on that machine.

* Don't enter any product key; the correct one is already in the image.

* The rest should be pretty much self-explanatory

At the end, it will ask if you want to deploy an image now.  You probably do.  Selecting Yes will cause the computer to reboot, then it will PXE boot back into FOG and apply the image you selected during the registration.  This will wipe out anything currently on the HDD!



# Imaging a Computer

NOTE: THIS WILL WIPE OUT EVERYTHING ON THE MACHINE'S HARD DRIVE!



This will reinstall our customized copy of whichever OS the computer was assigned during its registration.



To re-image a computer that is already registered:

* Log into the FOG web GUI

* Click the Host Management icon (computer monitor icon)

* Click "List All Hosts" (left side)

* Find the machine you want on the list, then click the "Deploy" icon (the one with the down arrow) beside it

* Confirm the action on the next screen, and the rest should happen automatically

    * If the computer is on, it will reboot itself (within a minute or two)

    * If the computer is off, it will turn itself on if you selected Wake On LAN on the web GUI.  If you didn't select that (or it didn't work for some reason),
go down and turn the machine on, and it will start imaging at that point.

This should be done to all the computers at least once a year to clear out any crap that people may have put on them.