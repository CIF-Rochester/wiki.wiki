# Setting up a new Windows Lab Computer

I'll fix up the formatting a bit more later :)

A little bit of backstory: 
The previous system [[Windows LDAP Authentication]] had a few teensy little flaws, namely relating to administration and security policies (Truly a niche only a Tech Director would care about, though this did frequently manifest itself in a user attempting to install or play a game and needing an administrator password).  It used a system called pgina.fork to create local accounts against our primary IPA server, [[Distress]].  It was minorly jank, but fully supported, and the documentation exists in the wiki in [[Windows LDAP Authentication]].  

Sometime in S2026, a decision was made to create a small, mini ad forest as a subdomain of cif.rochester.edu (ad.cif.rochester.edu) to allow windows computers to authenticate against by way of Windows Active Directory (Served by Windows Server 2012 R2 on [[Labesquire]]).  This system allows for much more control over the devices (since they share security policies, and new administrators can be made), though it also comes with some drawbacks.  

Chief among these drawbacks is the need for an implementation to sync passwords between Active Directory on [[Labesquire]] and FreeIPA on [[Distress]].  A new service was created (which will be uploaded to Github sometime soon), which provides users a way to sync their passwords between the two systems (Treating FreeIPA as the authority), and change their passwords.  The /member & /labaccess command of the the NauticockBot was also updated to implement new passwords in both portals.  The rollout of this will likely (fully) take 4 years, since, by that point in time, all users which were created in just one system will have graduated.  

## So, where to start

Connecting a Windows Client to an Active Directory Forest for authentication is something which is supported, but only in Windows Professional (We use Windows 11, but it should effectively be the same for 10, and previous versions, should you so desire).  Microsoft provides ISOs to install their operating system on their website.  Due to a small little bug on their part, you may have to modify things to allow the install of Professional instead of home, but this process is well documented in various parts on the internet.  

## So, it's installed now.  That's cool.  

Once Windows 11 Professional is installed, give it a static IP (This should be on Internet Network 2, since [[Labesquire]] is only accessible on that subnet), and set its DNS server to [[Labesquire]] as the primary and [[Distress]] as the secondary.  

This is, to say, set the DNS servers should be ```$$$.$$$.2.3``` & ```###.###.220.29```.  

If you really want to, in the future, you can provide a method for [[Distress]] to directly contact things on Internal Network 2, by connecting it directly via Ethernet, which removes the need to use [[Labesquire]] as a DNS server.  

## Connecting it to a domain.  
Here is the official documentation on how to connect Windows 11 to an AD domain.  Much of the rest of this page is derived from here: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain?tabs=cmd&pivots=windows-client-11

The basic jist is this: 

Open up the system settings <br>
Navigate to the system tab <br>
Navigate to the About tab in System <br>
Under device specifications, related links, there should be a link that says "Domain or Workgroup" <br>
From here you can hit "Change" which brings up a new screen.  <br>
Change the computer name, then click the Domain button, and type in "ad.cif.rochester.edu".  <br>

And, your computer should be authenticating against [[Labesquire]].  You can check if this is true by logging out of a local account and attempting to log in via an account in \AD (Your own should work).  

## Other Random stuff: 

We don't want the computers to show the last user who logged in, both for security's sake, and for the sake of ease on behalf of the user.  To do this, follow this: 

run ```secpol.msc```.  Select "local policies", then "security options".  Here, there should be something called "Interactive login: Don't Display last Signed In", or something to that effect.  Double click this, and select "Enabled".  

## To log in as a local account, 

Simply type in the username as ```COMPUTER\user```, where "COMPUTER" is the name of the computer, and "user" is the name of the local account.

For obvious reasons, you should refrain from adding additional local accounts beyond the one used to administer (which should have been done on install).    










