This guide will explain how to install Nvidia drivers on Ubuntu and Fedora systems.
The Fedora section was mostly borrowed from [this guide](https://github.com/Comprehensive-Wall28/Nvidia-Fedora-Guide)
# Starting Up
If you have any issues with installing/booting, follow these steps:
- When the computer first starts and you see the bootloader OS list, press E to change boot parameters.
- Look for the line that starts with ```linux``` and at the end of it add (with a space) ```nomodeset```, then hit Ctrl + X
This is a temporary fix that will let us proceed.

# Fedora
First off, please turn off secure boot. If you absolutely have to have it, follow these instructions (but seriously just turn it off).
To determine whether you have it or not, run ```mokutil --sb-state```

### Dealing with secure boot:
- Install the following package:
```
sudo dnf install kmodtool akmods mokutil openssl
```
- Enroll the key in MOK:
```
sudo kmodgenca -a
```
- Import the key
This will ask for a password, remember it for when you reboot
```
sudo mokutil --import /etc/pki/akmods/certs/public_key.der
```
- Reboot
On the next boot MOK Management is launched and you have to choose "Enroll MOK" (MOK management is a blue screen on startup)
- Choose "Continue" to enroll the key.
- Enroll by selecting "Yes".
- You will need to enter the password you created earlier.

### Installing the drivers
Start here if you turned off secure boot.
