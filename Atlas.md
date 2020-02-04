# Information
* IP = `###.###.220.20`
* Purpose = Microsoft App-V Server
* AFS client = No
* OS = Windows Server 2016 Standard
* Model = Dell PowerEdge 2900
* Architecture = x86-64
* Processor = 2 Intel Xeon 1.6Ghz Quad Core
* Memory = 8GB
* Storage = 1 146GB SAS HDD
* Redundant Power = Yes
***
Atlas is our Microsoft Application Virtualization (App-V) server for the [[Lab]]. It runs Windows Server 2016 Standard with App-V 5.1 from Microsoft Desktop Optimization Pack (MDOP) 2015.

Before this, Atlas was set up as a VM server, supposedly in a way that would be less processor-intensive than [[Sunstorm]]. It never really got used for anything (as far as we know), and it eventually was sidelined by a HDD failure (that its RAID somehow couldn't handle). For more info on its previous life, see [[Atlas (Former VM Server)]]. Atlas was deprecated in January 2020.

# Setup
**NOTE:** Our licenses for Windows Server 2016, SQL Server 2014, and MDOP were obtained (for free, under academic licensing) through the CS department's Microsoft Imagine Premium store. **If you do not have the license key for Windows Server and the installation discs for SQL Server and MDOP, you will need to do the following:**
* Find someone who's a CS major
* Have them obtain an account on the CS department's Imagine Premium webstore
* Use that account to download your (legal) free copies of Windows Server, SQL Server, and MDOP
  * For Windows and SQL Server, the "Standard" editions will suffice
**It is possible that Microsoft will discontinue this in the future**, in which case you are probably out of luck. So don't lose our licenses and discs!

## OS Installation
First, note that the installation media for Windows Server 2016 is around 5.5 GB in size. This exceeds the capacity of a DVD (4.7 GB), so burning it to a USB flash drive is your only option. Come back here when you're done wrestling with that.

The installation of Server 2016 is fairly straightforward, much like other recent versions of Windows. But be sure that you select the "Desktop Experience" version of the OS during installation. Otherwise, you will have **no GUI!!** (and App-V requires the GUI)

Once the installation is finished, give the server its static IP, and set the computer name (Atlas). Then, join the server to the domain, and move its account into the "Servers" OU. Once this is all done, log in using your lab account (instead of the local Administrator account).

You'll probably also want to enable Remote Desktop (RDP). To do this, open the Server Manager, select the local server, and in the summary section, it will say "Remote Desktop: Disabled". Click that link, and enable it in the window that pops up.

## SQL Server Installation
SQL Server requires that .NET Flamework 3.5 be installed on the server. To do that, open Server Manager, go to Manage -> Add Roles and Features, and as you go through the wizard, select ".NET Framework 3.5 Features" from the "Features" menu (left sidebar). Don't worry about the warning about missing source files (it will get those from Windows Update); just click through the rest of the wizard.

Now, insert the SQL Server 2014 DVD into the drive. Let the Autorun program start, then select "Installation" (left side), then select the top option (New SQL Server stand-alone installation). Follow the prompts until you reach the Setup Role page.

Select the first option ("SQL Server Feature Installation"). Then on the next screen, select Database Engine Services, Management Tools - Basic, and Management Tools - Complete (the last one might be overkill, but we'll leave it for now). This should add up to around 2.2 GB.

Now, keep clicking through the wizard (accepting the defaults) until you reach Database Engine Configuration. You will need to select users to be the database admins. With the default options selected, click "Add". On the window that pops up, enter "Domain Admins" in the search box, then click "Check Names". You should see Domain Admins become underlined. If it doesn't (and it complains), you've probably mistyped it. Once it's happy, click OK.

NOTE: There's probably a better group to use for this, but it won't let me select Administrators... I guess you could create a special one if you really wanted
to.

Now, click Next, then click Install. This will take a while... Hang in there! (Don't worry about it hanging on "Creating servicing cache folder"; just let it do
its thing)

## App-V Server Installation
Once that's done, insert the MDOP DVD into the drive. Open it in Explorer and navigate to the App-V 5.1 Server folder, and run the installer in that folder as an administrator. Hit "Install", and accept the license terms. On the feature selection screen, select all 5 options.

Accept the defaults for the next several options, until you reach the Prerequisites screen. At this point, it will complain that various prerequisites aren't installed. Go down the list, expanding each section, and use the Server Manager to install the necessary roles and services. When you're done, hit the button to check the prereqs again. Repeat until it's happy.

On the next screen, it will ask what group should be authorized to manage App-V. Enter "CIF\Domain Admins" (no quotes) in the box. Also on this screen, set the port binding for the management web server to 8000. Hit Next.

On that screen, set the publishing server binding port to 8001. Next.

Now it wants configuration for the reporting server. Set its binding port to 8002. Guess which button you need to hit?

Hit Install. Believe it or not, this only takes a minute, if that.

Also, note that you'll need to add firewall exceptions for the App-V web interface. Go to Control Panel -> Windows Firewall and add inbound rules allowing ports 8000 through 8002 in on domain networks.

## Network Share
You'll need to create a network share that you'll transfer your sequenced packages to. Set this up with whatever permissions you think are appropriate/seem to work. Just make sure you always copy your packages here when publishing them, for organization's sake.

# Next Steps
That should be about it for setting up Atlas. Now, you'll need to find a machine (preferably a VM running the lab image) to run the App-V Sequencer on. There are plenty of good resources online about this; a quick Google search should turn some up. (Or, to put it a different way, I'm a professional lazy-butt who hasn't gotten around to documenting that process here yet - I'll get to it eventually.)