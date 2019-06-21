## Information
* IP = 192.168.1.3 (inside lab network)
* Purpose = Lab Imaging Server
* Kerberized logins = No
* AFS client = No
* OS = Debian 8
* Model = Dell Optiplex GX620
* Architecture = x86
* Processor = 3.0GHz Intel Pentium 4 HT
* Memory = 2GB
* Storage = 160GB SATA HDD
* Redundant Power = No

Lucifer is the server that holds the operating system images, software installers, etc. for the lab computers and allows for these computers to be centrally managed. It runs the open-source FOG cloning and management software ([http://www.fogproject.org]).

Because this server resides within the lab network, it can only be accessed from within said network. Thus, if you need to log into Lucifer (either via the standard Linux console or via the FOG web GUI), you must either use a lab computer or plug your own computer into the lab network using one of the spare Ethernet cables floating around the lab tables.

See [[Using The FOG Image Server]] to get an idea of what you can do with this machine.

## Setup
You may want to read [this](https://wiki.fogproject.org/wiki/index.php?title=Installation_on_Debian_Lenny) article for more info. [This](https://wiki.fogproject.org/wiki/index.php?title=Installation].) may also be useful.

Install Debian on the server. The usual settings are fine. You could create a separate partition (or even use a second HDD) for the images/snapins/whatever, but that isn't strictly necessary.

When connecting the server to the network, be sure that it is connected to the lab switch (right side of cage), not the UR switch (on the rack). This is because FOG only needs to interact with the lab computers, not with the outside world (except for simple things like downloading updates). Thus, putting it on the UR network would be unnecessary, and avoids some potential security issues (and saves a hop in the network path). The only issue is that you'll have to come down to the lab to log into it, but that shouldn't be a big deal.

Once you have it connected to the correct switch, give it a static IP on the lab network (192.168.1.x range). Keep the IP you choose handy, as you'll need it quite a bit (unless you set up DNS for it, but even then you'll probably find yourself needing the IP sometimes).

Once you're in the newly installed OS, follow the instructions below under "Updating FOG" to download and install the latest version of the FOG software. With this being a new installation, however, the installer will ask a few extra questions. Most of them are pretty straightforward, and the ones that aren't pretty much amount to:
* You are setting up a normal server (not a storage node)
* You will not be setting up DHCP on this server ([[Frank]] handles that)

Once all that is entered, let the installation script do its thing. It will install and configure all the required packages automatically. When prompted, open the FOG web GUI and click the button to install the database schema. After that, you should be pretty much set.

Now, you'll need to set up the lab's DHCP service to send out the necessary information for the lab computers to PXE boot off the FOG server. You can either configure [[Frank]] to send out the necessary information, or set up ProxyDHCP using dnsmasq on Lucifer per the instructions at [https://wiki.fogproject.org/wiki/index.php?title=ProxyDHCP_with_dnsmasq]. The latter is our current setup, but it may change.

One other note: We had issues with the default TFTP server when using dnsmasq for ProxyDHCP. In our case, we had to disable tftpd-hpa and instead enable the TFTP server built into dnsmasq. After that, it worked.

At this point, you should be ready to go. Now you have to create images and snapins and deploy them to the computers!

## Maintenance
### Updating FOG
As with most software, the FOG server software does get updates fairly often, and so our installation should periodically be updated to the latest version. To update FOG, log into Lucifer, then do the following:

Download the latest tarball (note the name of the file it downloads):
<pre>wget --trust-server-names https://sourceforge.net/projects/freeghost/files/latest/download
</pre>
Unzip the package (replace the Xs with the correct numbers):
<pre>tar -zxvf fog_1.X.X.tar.gz
</pre>
Then run (again, replace the Xs with the correct numbers):
<pre>sudo -s
cdfog_1.X.X/bin
./installfog.sh
</pre>
and follow the prompts to install the update. Note that it will prompt you to log into the FOG web GUI on another computer (or, if you're on SSH, outside the SSH window) to install the new database schema.

Once all that is done, you should be all set. You may want to delete the installation files to save disk space, but other than that, go ahead and exit the sudo environment and log out.

## Fun Facts
* The name of this server was coined by Steven Broida '18 (Tech Maintenance Director, 2016), who gives the name "Lucifer" to every computer he owns...