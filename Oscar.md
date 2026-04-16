Oscar is a 2013 "Trashcan" Mac Pro we recieved from ECM at the end of the 2024-2025 year.

## Hardware
Component | Specs
--- | ---
System | 2013 Mac Pro
CPU | Intel Xeon E5 @3GHz
Cores | 8
RAM | 32GB
Main Storage | 250GB SSD
GPU | AMD FirePro D700
OS | MacOS Sequoia

## Installation

Special installation needed for OSes higher than MacOS 12 Monterey:
If the Mac has OS X Mavericks, you should upgrade to MacOS Sierra from [this page](https://web.archive.org/web/20250907165837/https://support.apple.com/en-us/102662). Then upgrade to Monterey via the Mac App Store (shouldn't require an Apple ID). This is the highest a late 2013 Mac Pro can offically go.
Follow the instructions [here](https://dortania.github.io/OpenCore-Legacy-Patcher/START.html) in order to upgrade past that, but this will only go so far since this is an Intel-based mac (as of writing, MacOS Tahoe will NOT work with this machine and it is imperative that you do not attempt to upgrade to it until it is supported by OCLP).

Also of note is the LDAP authentication we were using seems(?) to be non-functional past MacOS Catalina, so Mac computers must be linked to the Active Directory