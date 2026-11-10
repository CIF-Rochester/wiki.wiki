This is Hosnian's previous iteration, since it contains much information it can still be useful

Hosnian is presently the server in which CIF runs multiplayer games on.  As of present CIF operates a service to run Minecraft servers for Student Organizations at the University of Rochester.  As such, Hosnian's primary purpose in life is to run Minecraft servers, which are managed via a program called Pufferpanel.  Hosnian started doing this task in Fall of 2025.   

At one point in time, Hosnian was CIF's Publically Accessible Linux Server, which has been described as being "Similar to CSUG's Cycle Machines).  [[Q]] replaced it for this purpose in Fall 2025, which was in turn replaced by [[Roundtable]] in Spring 2026.  It's origins are unknown, but it is thought to have been donated in 2019.  


# Hardware
Component | Specs
--- | ---
Model | PowerEdge R620
CPU | Intel Xeon E5-2680 v2 (40) @ 3.600 GHz
Cores/Threads | 20/40
RAM | 128GB
Storage | 2x136GB, 8x1TB HDD
RAID | 2 HW RAID Disks: 136GB, 6TB (Configure in BIOS)
IPs | eno1: `***.***.220.13`
GPU | 0b:00.0 Matrox Electronics Systems Ltd. G200eR2
OS | Ubuntu Server 20.04
PSU Count | x2

# For Pufferpanel
See, [Setting up a Minecraft server with PufferPanel](https://github.com/CIF-Rochester/wiki/wiki/Setting-up-a-Minecraft-server-with-PufferPanel).  



# Oooooo Disclaimer!
Anything below this line is considered outdated information, and is only included here for reference.  If you would like to see how to set up a server, please view the appropriate pages.  

## Member Web-Hosting

Members are allowed to host a web server on Hosnian. Currently, we only allow short-term projects to be hosted on Hosnian (for example, an assignment for a class). If the member wants longer term hosting, it should be hosted on [[Normandy]] or any other dedicated VM server.

## Hosting Options

Hosnian supports hosting servers with:

- [Python + Flask + Gunicorn](#python--flask--gunicorn)
- [Docker](#docker)

Tech directors may add more options to this at their own discretion.

The member can choose a hostname for their server (which must end with `.cif.rochester.edu`).

### Python + Flask + Gunicorn

> Note:
>
> The member's project has to be set up in a slightly particular way. It should contain a `requirements.txt` file, which includes gunicorn. should also have a `wsgi.py` file which starts the web server when run with `gunicorn ... wsgi:app`

For installing a web server with hostname `example`, the following steps should be performed:

1. Add a CNAME record pointing `example.cif.rochester.edu` to `hosnian.cif.rochester.edu` ([[DNS Management]])

2. Created a user named `example` on Hosnian: `sudo useradd --system --disabled-password --shell /bin/bash example`. Thenn, create a group named `example-manage` and add the lab account usernames for anyone who should be able to manage the server:

```
sudo addgroup example-manage
sudo adduser <member_lab_account> example-manage
```

3. Give the members permission to become `example` user. Run `sudo visudo` and add the following lines at the end. Note: you have to change the hostname to be only uppercase letters, underscores, and numbers for this file.

```
Cmnd_Alias EXAMPLE_CMDS = sudo -i -u example
%example-manage ALL=(ALL) NOPASSWD: EXAMPLE_CMDS
```

4. Create the folder `/var/www/example` and make it RW by the user/group `example` with `chown example:example /var/www/example`.

5. Add an entry to the web server table `/var/www/servers.txt` (this is purely for book-keeping, but its important this is kept up to date). The redundant entries are used in case some of the names need to different from the standard naming for any reason.

```txt
# add at the bottom of the file

Hostname: example
CreatedAt: <todays_date>
User: example
Group: example-manage
Directory: /var/www/example
Service: member-example
Nginx: /etc/nginx/{sites-available,sites-enabled}/example
```

6. Have the member download their code into `/var/www/example` (i.e. using `scp`). Then navigate into the folder, create a venv with `virtualenv venv`, active it with `source ./venv/bin/activate`, then `pip install -r requirements.txt`. (before running these commands, log in as `example` with `sudo -i -u example`).

7. Create a systemd service at `/etc/systemd/system/member-example.service`:

```service
[Unit]
Description=Member gunicorn server for example
After=network.target

[Service]
User=example
Group=www-data
WorkingDirectory=/var/www/example
Environment="PATH=/var/www/example/venv/bin"
ExecStart=/var/www/example/venv/bin/gunicorn --workers 1 --bind unix:example.sock -m 007 wsgi:app

[Install]
WantedBy=multi-user.target
```

8. Run `sudo systemctl start member-example` and `sudo systemctl enable member-example` to start the server and make it run at boot. Check status with `sudo systemctl status example` and hope it worked.

9. Create nginx config at `/etc/nginx/sites-available/example`:

```
server {
    listen 80;
    server_name example.cif.rochester.edu www.example.cif.rochester.edu;

    location / {
        include proxy_params;
        proxy_pass http://unix:/var/www/example/example.sock;
    }
}
```

10. Enable the nginx config with `sudo ln -s /etc/nginx/sites-available/example /etc/nginx/sites-enabled`

11. Run `nginx -t` to check that you typed in the config properly, then `sudo systemctl restart nginx` to get nginx to see the new config

At this point, assuming DNS records have propagated, the page should be able to be loaded at `example.cif.rochester.edu`.

1. Find it's entry in `/var/www/servers.txt`. In the rest of these instructions, a name enclosed in angle brackets should be replaced by the field in its entry.
2. Run `sudo systemctl disable <Service>` and `sudo systemctl stop <Service>`
3. Delete files listed in the <Nginx> field of the entry
4. Delete `/etc/systemd/system/<Service>.service`
5. Delete directory `<Directory>`
6. Remove user group `Group` and user `User`
7. Restart nginx service: `sudo systemctl restart nginx`
8. Clean up sudoers file (undo step 3 of setup)

### Docker

TODO