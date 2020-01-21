## Information
* IP = 128.151.220.58
* Purpose = Minecraft server
* Predecessor = [[cubes]]



Hedrons is a Debian-based system used to run a Minecraft server for CIF. Hedrons has static IP 128.151.220.58.

## Setup
Once you've set up the standard Debian installation, there are a few necessary packages you'll need to install from the repositiories:
<pre>
apt-get install screen
apt-get install openjdk-7-jdk
</pre>
Note that some option-selecting boxes will pop up throughout the builds. These install are for screen and for Java, which is required for Minecraft to run.

Once you've done all of that, it's time to set up Minecraft itself. Now the directory structure is needed. Here the world name will be primus:
<pre>
cd ~
mkdir minecraft
cd minecraft
mkdir primus
cd primus
</pre>
Next download the Minecraft server software. Ensure that the following is still the most recent server version before downloading:
<pre>
wget https://s3.amazonaws.com/Minecraft.Download/versions/1.8.3/minecraft_server.1.8.3.jar
</pre>
Create a startup script for the server. It should be relatively short, containing only the following:
<pre>
#!/bin/bash
java -Xms1G -Xmx1G -jar /root/minecraft/primus/minecraft_server.1.8.3.jar nogui
</pre>
Now, make the file executable:
<pre>
chmod +x primus.sh
</pre>
Attempt to run the server. This will fail, but will also generate some additional files:
<pre>
cd ~/minecraft/primus
./primus.sh
</pre>
Edit the eula.txt file to indicate that you accept the terms and agreements. Now you can restart the server, but first put it into a screen session:
<pre>
screen
./primus.sh
"control a" and then 'd' to escape from the screen
</pre>
To Enter the screen where the minecraft program is running, type "screen -r"
## Admin Server Information
By default, there are no server side mods for this server and there are no plans for adding modding support.

There is a whole slew of commands that can be run from the command line that will change how the game works at runtime

A few of the important ones that Admins of this server should know are below

<strong>stop</strong>
<pre>
 Saves and terminates the program. Will need to be started up again
</pre>
<strong>whitelist</strong>
<pre>
whitelist add <player>
whitelist remove <player>
these commands allow the Admin to place a person's Minecraft username in the whitelist
</pre>
<strong>op</strong>
<pre>
op <player>
This gives a user full Admin privileges.
ONLY use this if you want to do server maintenance as a client
</pre>
<strong>ban</strong>
<pre>
ban <player>
ban-ip <IP address>
The blacklist cannot be turned off
</pre>
<strong>pardon</strong>
<pre>
pardon <player>
This removes a player from the blacklist
</pre>

For a more comprehensive list of server commands look at http://minecraft.gamepedia.com/Commands