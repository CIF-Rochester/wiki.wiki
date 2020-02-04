Gentoo was CIF's private mirror for the Gentoo portage tree. All Gentoo machines used this to sync the portage tree with, rather than anything else.

It appears to be offline as of December 2016 (no response from pinging its IP, and as far as we know, we no longer have any Gentoo machines).

Gentoo was hosted as a Gentoo-based jail on [[Sunstorm]], and has a static IP of `###.###.220.23`

## Setup
The set up for the server is relatively simple: just get the package
<pre>
emerge gentoo-rsync-mirror
</pre>
And follow the instructions it gives for setup.

Make the update file executable, and run it one first time
<pre>
chmod +x /opt/gentoo-rsync/rsync-gentoo-portage.sh
/opt/gentoo-rsync/rsync-gentoo-portage.sh
</pre>

To ensure that the mirror starts up automatically,
<pre>
rc-update add rsyncd default
</pre>
Then, reboot the server

## TODOs
* Look into putting [[CIFPortage]] onto this server (if we want to bring that back at all...)