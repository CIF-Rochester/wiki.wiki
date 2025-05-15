Malachov is CIF's Minecraft server. It is hosted as a VM on [[Normandy]].  It has since been renamed to excelsus and decommissioned.

# Hardware
Component | Specs
--- | ---
CPU | N/A
Cores/Threads | 12/12
RAM | 24 GB
Storage | 120 GB
RAID | N/A
IPs | `***.***.167.69`
GPU | None
OS | CentOS 8

# Minecraft Server

The server is managed using a local [Multicraft](https://multicraft.org) server.
You can access the management portal at https://malachorv.cif.rochester.edu:7070
(only accessible using 220 VLAN).

End users can join the server at `minecraft.cif.rochester.edu:443` or `malachorv.cif.rochester.edu:443`.

A creative Minecraft server (with a copy of the survival world) is also available on the same domains, at port `25575`.

## Transition Procedures

Procedures for the old tech director to give access to new directors:

1. Log into the Multicraft panel as a superuser
2. Go to the 'Users' tab
3. Create a new user for each new tech director, with superuser global role
4. Have each new tech director change their password from the temporary ones
   set in step 3.

## Updating Minecraft Version

There's an 'Update Minecraft' button in the 'Settings' panel, but doesn't seem
to work properly for the newest versions of Minecraft. Here is a manual process
to upgrade the server's Minecraft version:

1. Download latest server jar from https://minecraft.net to `/home/minecraft/multicraft/jar`.

2. Rename the downloaded `server.jar` to `server-<VERSION>.jar`.

3. Duplicate another `.jar.conf` file (ex. `server-1.17.1.jar.conf`) and adjust
   the name field in the new `conf` file to say something like `Minecraft <VERSION> Server`.

4. Make sure the `.jar.conf` is named `server-<VERSION>.jar.conf`, to match the
   new jar file.

5. In the multicraft panel, change the "Server JAR" option to the new server.
   The world should probably be refreshed too.

### Converting worlds from Paper/Bukkit to Vanilla

Go into the server folder (probably `.../servers/server1`) and do:

```sh
cp -R [world]_nether/DIM-1 [world]/DIM1
cp -R [world]_the_end/DIM1 [world]/DIM-1
```

Make sure to give the `minecraft` user permission to access the Nether and End files, otherwise
the server will crash.

### Using Fabric

You need to put the correct vanilla server jar in the server folder named `server.jar`, and the
`fabric-server-launch.jar` should be in the Multicraft jar folder.

## Network Configuration

`firewalld` is used to allow connections to the server. Ports are opened for the management portal, `443` is forwarded to `25565` for the Minecraft server, and `25575` is opened for the creative server.

To open a new port, run `firewall-cmd --zone=public --add-port=<port>/<tcp/udp>`

To forward a new port, run `firewall-cmd --zone=public --add-forward-port=port=<incoming port>:proto=<tcp/udp>:toport=<to port>`

## Getting superuser Access in the Multicraft Panel

In case a previous tech director left without giving the new ones superuser accounts
on multicraft, you can follow these steps to set up a new one.

SSH into the server. `sudo -i` to become the root user. Now log into the panel database:

```sh
mysql --user=multicraft --password=[HIDDEN] multicraft_panel
```

*The password can be found with `cat /home/minecraft/multicraft/multicraft.conf | grep dbPassword`.*

Now, generate the password hash. It uses a SHA-512 crypt, which can be done in python with:

```sh
pip install passlib
python -c 'import passlib.hash; print(passlib.hash.sha512_crypt.encrypt(\"<PASSWORD>\", rounds=50000)'
```

Copy the output of that python command.

Back to the database, run

```sql
INSERT INTO user (name, password, email, global_role) VALUES ("<USERNAME>", "<PASSWORD HASH>", "<EMAIL>", "superuser");
```

To give the new user permission to manage the server, find the user's id and the server's id:

```sql
SELECT (id) FROM user WHERE name = "<USERNAME>";
SELECT (id) FROM server_config;
```

Now run

```sql
INSERT INTO user_server (user_id, server_id, role) VALUES (<USER_ID>, <SERVER_ID>, "owner");
```

And the new user should be set up now.

## Technical Details

This section may not be entirely accurate, but it attempts to describe how the
server is set up to run.

### Multicraft

`malachorv` runs multicraft, which gives a web-based management panel for the
server.

A daemon should be running for it, but if it's stopped, you can run:

```sh
sudo -i
/home/minecraft/multicraft/bin/multicraft start
```

to get it running again.

To daemon also servers the web management portal on port `7070`.

### Minecraft server

The server is configured to listen on port 25565 (default for Minecraft), but 443 is forwarded to 25565 through `firewalld`.