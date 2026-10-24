CIF is lucky to be in possession of a very rare variant of the Apple II. It's got quirks even by apple II standards.

## Hardware
Component | Specs
--- | ---
System | Apple IIC Plus
CPU | 65c02 @ 1/4mhz
RAM | 128kb
Storage | None
Drives | 3.5" Floppy drive
OS | Applesoft Basic (built in)

This computer is old, but also new by Apple II standards. The important differences are:

- No cassette port, at all. You can't even add one
- Much more ram (the original only shipped with up to 48kb)
- 3.5" floppy drive, see notes
- The CPU can go up to 4mhz (all other Apple IIs run at 1mhz)
- No expansion slots. The IIc/IIc Plus come with built in hardware that takes up these "slots"
- Applesoft Basic built in instead of Integer Basic

## Running Apple II software
In order to use Apple II software, it must be loaded from the serial port (marked with a phone) using the [ADTPro](https://github.com/ADTPro/adtpro). This will require adapting either a real serial port, or a USB to serial adapter to the II's port, and it is not standard. TODO: add wiring diagram. The Apple II disk format cannot be read in any other disk drives.

The floppy drive in this thing is wrong. No Apple II besides the IIGS (and that thing is weird in it's own right) shipped with a 3.5" disk drive. As a result, very little software supports it. When searching for software, look for a .po file that is 800kb large. However, ProDOS games can be written to an 800kb disk. The internet is your friend when determining what will or will not run.

Another thing to note is the CPU speed. By default it runs at 4mhz, which in many cases can cause things to be much to fast. Holding the Esc key on startup will activate 1mhz mode.

One last thing. When restarting the computer, it may display random characters and/or not boot to a disk or the basic prompt. If it displays characters but reaches the prompt, it's ok to continue. If it does not, turn the computer off and leave it for a few seconds to fully clear the ram, then turn it back on.

## Future Expansions
The IIc Plus (and the IIc for that matter) are very limited in how they can be upgraded. The few upgrades that can be done are:
- Adding a 5.25" disk drive. Note that you must use a IIc disk drive, Disk II drives may not work. Additionally the computer will only boot from the built in drive
- Adding ram. A daughterboard can be added to add an additional 1mb of ram to the system.
- Adding a mockingboard. For the (admittedly few) games that support it, the mockingboard will add additional sound capabilities. However you will need to specifically purchase a Mockingboard 4c+, which sits between the CPU and motherboard.
- Adding a mouse. Some stuff works with a mouse, namely Apple DeskTop. An original Macintosh mouse should be compatible.
