**These steps should be performed before removing the graphics card.**

## With Yaboot as the Bootloader
A PowerPC Xserve will not boot if the graphics card is removed because Yaboot (the Debian PPC boot loader of choice) requires a monitor in the event that it needs to present options for entering Yaboot or booting from a disc. The fix is to skip the bridge script which causes this and boot directly from the Yaboot binary. A CD can still be booted from by holding C at boot time&mdash; Open Firmware handles this and the bridge script is largely unnecessary.

Boot into Open Firmware (See [[Booting-into-Open-Firmware]]. Once in Open Firmware, you will need to enter the following command. The <code>2</code> is the number of the Yaboot partition. For Debian installations, it is likely to be on <tt>sda2</tt>.
<pre>setenv boot-device hd:2,yaboot</pre>

Enter <code>mac-boot</code> to boot into the operating system. The Xserve can now boot headlessly. This fix was discovered on this [mailing list post](https://lists.ozlabs.org/pipermail/linuxppc-dev/2010-March/081324.html) from a PPC Linux mailing list.