## Information
* caption = The Puppet Master (Project 2501) from Ghost in the Shell.
* IP = `###.###.220.251`
* Purpose = Tech director-only file repo
* Kerberized logins = Yes
* AFS client = Yes
* OS = Debian 7.8
* VM = [[Sunstorm]]



Puppet Master is a file server VM on [[Sunstorm]] used for files which only the tech directors should have access to. It should remain shut down when not in use, and requires a password to decrypt the disk on boot.

This will likely soon be replaced with a hidden and access-restricted network share on [[Labmistress]] or another Windows server, as accessing the files on here has proven to be unnecessarily complicated, even for something secure like this. The future share may include a separate, encrypted archive inside it for the most sensitive (and least commonly changed) data.

## Using Puppet Master
To use Puppet Master, you will first need to start it up. Shell into [[Sunstorm]] and run the following, entering the encryption passphrase to decrypt the disk.
<pre> xm create XenVMs/puppetmaster.cfg
 xm console PuppetMaster

</pre>You can now exit the VM by pressing <tt>ctrl+]</tt>.


Now you can pull the tech director repository by running the following on your own computer, where <code><cifid></code> is your cifID:
<pre> git clone <cifid>@puppetmaster.cif.rochester.edu:/tech_directors/.git

</pre>You can then push your changes with a simple <code>git push</code>.


Once you're done, you should shut down the VM by running the following on [[Sunstorm]].
<pre> xm destroy PuppetMaster

</pre>
## Setup

### VM Setup
* Copy the <tt>XenVMs/skeleton.cfg</tt> file as <tt>XenVMs/puppetmaster.cfg</tt>
* Create the LVM partition with <code>lvcreate -L15360 -nPuppetMaster Primary</code>
* Modify <tt>XenVMs/puppetmaster.cfg</tt>
  * Set <code>name = "PuppetMaster"</code>
  * Set <code>disk = ['phy:/dev/Primary/PuppetMaster,xvda,w']</code>
  * Set <code>extra = "PuppetMaster/exit/always_halt=true -- console=hvc0"</code>
  * Comment out <code>bootloader = "pygrub"</code>
* Run <code>xm create puppetmaster.cfg</code> to "turn on" the virtual machine

### Debian OS Setup
Run <code>xm console PuppetMaster</code> on Sunstorm to enter the VM console for the Puppet Master system. You can exit the console and return to Sunstorm at any time by pressing <kbd>ctrl-]</kbd>. Configuration options not explicitly stated here should be intuitive.
* The installer claimed it could not find a default route for connecting to the internet
  * Select "no" when asked about continuing without a default route
  * Select "Configure the network manually"
  * IP Address: <tt>###.###.220.251</tt>
  * Netmask: <tt>255.255.255.0</tt>
  * Gateway: <tt>###.###.220.250</tt>
  * Nameserver: <tt>###.###.220.32 ###.###.220.31 8.8.8.8</tt> (only the first three will be put in <tt>/etc/resolv.conf</tt>)
* Hostname: <tt>puppetmaster</tt>
* Domain Name: <tt>cif.rochester.edu</tt>
* Partition Disks
  * Select "Guided - use entire disk and set up encrypted LVM"
    * Select the drive to use
    * Select "All files in one partition"
* Software Selection
  * Select only SSH Server and Standard System Utilities
* Install the GRUB boot loader on a hard disk
  * Install GRUB to the master boot record
On Sunstorm, edit <tt>XenVMs/puppermaster.cfg</tt> again to comment out the kernel, ramdisk, and extra lines under the heading that says to comment them out after installation. Then restart the VM with the new config by running the following on Sunstorm:
<pre>xm destroy PuppetMaster
xm create XenVMs/puppetmaster.cfg</pre></code>

### Debian Configuration
Install Git and Vim. The tech director repository should be recreated from a preexisting copy if possible.
<pre> apt-get install git vim

</pre>Create the tech director repository directory.

<pre> mkdir /tech_directors
 cd /tech_directors
 chmod -R 775 /tech_directors
 chmod g+s /tech_directors
 git init #or do a git pull if a copy of the repo already exists
 git config receive.denyCurrentBranch ignore
