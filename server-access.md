# How to log in to CIF Servers (Cage Hardware)

This is a simple guide for logging into CIF's various servers. This guide will use our general use server, [Hosnian](https://github.com/CIF-Rochester/wiki/wiki/hosnian), as an example.

For a full list of our servers, see [Cage Hardware](https://github.com/CIF-Rochester/wiki/wiki/Cage).

## Step 1 - Get a Lab Account
Make sure you have a CIF lab account. Even if you are not a CIF member, you can get a CIF lab account. All you have to do is fill out the form on [this page](https://cif.rochester.edu/join-cif/).

## Step 2 - Decide on a Server to use
Each server has specific purposes. Make sure you're using the correct one for what you want to do.

For a full list of our servers, see [Cage Hardware](https://github.com/CIF-Rochester/wiki/wiki/Cage).

As stated previously, [Hosnian](https://github.com/CIF-Rochester/wiki/wiki/hosnian) will be used for this guide.

## Step 3 - SSH (Connect to the server)
Open up a terminal on your computer. On Windows, you can use Powershell or Command Prompt. On Linux, use your terminal. On MacOS, use your terminal.

Type out the command: `ssh yournetid@hosnian.cif.rochester.edu` , replacing `yournetid` with your netid.

Your terminal will ask you something like: `Are you sure you want to continue connecting (yes/no/[fingerprint])?`

Just type `yes` and hit enter.

Then, enter your password.

That's it! You're good to go.

## Step 4 (Optional) - File Transfer

To transfer files between your computer and a CIF server, you can use `sftp`. 

Just like before, open up a terminal on your computer. On Windows, you can use Powershell or Command Prompt. On Linux, use your terminal. On MacOS, use your terminal.

Type out the command: `sftp yournetid@hosnian.cif.rochester.edu` , replacing `yournetid` with your netid.

That's it! You can start transferring files to and from a CIF server.

## Step 5 (Optional) - Install Termius or WindTerm
[Termius](https://www.termius.com/) is a paid SSH and SFTP GUI client, that you may be able to get for free from [Github Student](https://education.github.com/students). Log in with your UR account and you can get Termius free while you are a student at UR.

If Termius doesn't work out, another good GUI SSH and SFTP client is [WindTerm](https://github.com/kingToolbox/WindTerm/releases/tag/2.5.0), which is free.

Your settings for these clients should be:
* Address: hosnian.cif.rochester.edu
* Username: yournetid
* Port: 22


## Step 6 (Optional) - Connect to CIF servers off campus
You can use the University's [VPN](https://tech.rochester.edu/services/remote-access-vpn/), and repeat the above steps to access the servers from off campus.

## Help!

If you are having difficulties with these instructions, please use the `#ask-cif` channel in our [Discord Server](https://discord.gg/TMKXqJc), we'll get back to you soon!