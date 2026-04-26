This page is dedicated to setting up a new server.  If you wish to set up a lab computer, see [[Setting up a new Lab Computer]].  As with the "Setting up a new Lab Computer" page, these instructions serve as a general checklist when setting up a new server.  For more details, see each process' individual page.

# Installation
Install your operating system of choice.  At the time of writing (December 2025), the majority of CIF's servers are Debian based with a select few running RHEL.  In either case, ensure that the server is set with a static IP, DNS servers, gateway, etc.  Such information should be as follows:

Item | 220 vLAN | 167 vLAN
--- | --- | ---
IPs | see [[Network Map]] | see [[Network Map]]
Gateway | `***.***.220.250` | `***.***.167.65`
DNS / Name Servers | `***.***.167.66`,`***.***.167.67`, `1.1.1.1`, `1.0.0.1` | `***.***.167.66`,`***.***.167.67`, `1.1.1.1`, `1.0.0.1`
Subnet Prefix Length | 24 | 27

As per convention, servers should have an IP between ***.***.220.1 and ***.220.39.  The number of servers on the 167 VLAN should be kept to a minimum.  Unless it is a DNS server, Web server, or has a VM performing that task, it should be on the 220 subnet.  If said server is in fact a DNS server, its IP must be ***.***.167.66 or ***.***.167.67

# IPA (if applicable)
If the server requires IPA client, the installation is identical to that of a lab computer.
```
sudo apt install freeipa-client
sudo ipa-client-install --mkhomedir
```

If the server also requires automount, NFS automount can be set up with ```sudo ipa-client-automount``` and editing ```/etc/nsswitch.conf``` to include ```automount:  files sss```
# IT Authentification
IT's authentification works by adding a new user named "spscanner," giving it a specific SSH key, providing IT a backdoor into CIF servers.  This should be done for all servers.

## Configuring home_local (Kerberized servers only)
You need to edit the auto.master file on debian to overide what freeIPA is telling it to do, to run a script first.  ```nano /etc/auto.master```
Add the following line above the uncommented lines:
```
/home  program:/etc/auto.home.program
```

Create ```/etc/auto.home.program```, a script which determines if a user is an IPA user of a local one by scanning the /etc/passwd file.  Is this elegant, no.  Does it work, yes.

```
#!/bin/sh

USER="$1"
ENTRY=$(getent passwd "$USER")
[ -z "$ENTRY" ] && exit 0
if grep -q "^$USER:" /etc/passwd; then
    exit 0
fi
echo "-fstype=nfs4,sec=krb5p,rw,soft,intr lal.cif.rochester.edu:/mnt/nfs_share/$USER"
```

Change permissions
```
sudo chmod 755 /etc/autofs/auto.home.program
```
Restart autofs
```
sudo systemctl restart autofs
```
Create a new /home_local directory
```
mkdir /home_local
```
#Create a new directory in there for each of your users, where <USER> is your user.  You have to do this for EACH local user, cifadmin, spscanner, should be the only ones.  If the spscanner user doesn't exist yet, create it with ```sudo adduser spscanner```
```
mkdir /home_local/<USER>
```
You should also probably change ownership and whatnot, but these are by default 777d, so it's fine-ish.  CIF <3 Data Security and all that jazz.

Change your LOCAL user's home directory to the new /home_local/<USER> directory you just created.
```
sudo usermod -d /home_local/<USER> <USER>
```
As a note, when you do this, you cannot be ssh'd (Or logged in) as the user you are changing the directory for.  You also may need to kill some processes with the kill command.  Make sure to investigate what these are before killing them with systemctl status PID, if it prompts you with a PID as the reason why usermod can't run.

## Setting up spscanner
If the spscanner does not exist yet, create it with ```sudo adduser spscanner```.

For the rest of this tutorial, I will assume the spscanner's home directory is ```/home/spscanner```.  Note that if you followed the steps above, the home directory will actually be ```/home_local/spscanner```

Create ```/home/spscanner/.ssh``` if it doesn't already exist with ```sudo mkdir /home/spscanner/.ssh```

Create ```/home/spscanner/.ssh/authorized_keys```.  This file should contain a singular line: an SSH key.  I recommend pulling this key from another server or emailing IT for help.

Edit ```/etc/ssh/sshd_config``` and modify the AuthorizedKeysFile line to be as follows:
```
AuthorizedKeysFile      %h/.ssh/authorized_keys
```

Give ownership and permissions:
```
sudo chown -R spscanner:spscanner /home/spscanner/.ssh/
sudo chmod 700 /home/spscanner/.ssh/
sudo chmod 600 /home/spscanner/.ssh/authorized_keys
```

Finally, restart SSH
```
sudo systemctl restart sshd
```

# CIF Agent
In order to monitor CPU, memory, and disk usage of our servers, CIF uses small agents that sent packets from their host machines to a server monitor web portal at status.cif.rochester.edu.  Installing the agents is quite simple.

Create a home directory for the agent.  Typically, it is located at ```/metrics-agent```.  However, for RHEL based systems, SELinux prevents executables from being run in ```/```.  For RHEL operating systems such as CentOS and Rocky, the agent's directory is ```/opt/metrics-agent```.  The rest of this tutorial will assume the home directory is ```/metrics-agent```

Add the agent.  While you can technically clone the agent from github, the code is so short and straightforward that I find it easier to simply copy the code into a new file.  ```sudo nano /metrics-agent/metrics_agent.py```
```
import time
import socket
import requests
import psutil
import subprocess

SERVER = "http://status.cif.rochester.edu:5000/ingest"
HOSTNAME = socket.gethostname()

with open('/etc/os-release', 'r') as f:
    lines = f.readlines()
os = "Unknown"
for line in lines:
    if line.startswith("NAME="):
        os = line[(line.index('\"') + 1):line.rindex('\"')]
services = []
while True:
    payload = {
        "name": HOSTNAME,
        "cpu": psutil.cpu_percent(interval=1),
        "mem": psutil.virtual_memory().percent,
        "disk": psutil.disk_usage(__file__).percent,
        "os": os,
        "status": "Active",
        "services": []
    }
    for service in services:
        stdout = subprocess.run(f'systemctl status {service}'.split(' '), stdout=subprocess.PIPE, encoding="utf-8").stdout.split('\n')
        for line in stdout:
            if 'Active: ' in line:
                payload['services'].append({'name': service, 'status': line.split(';')[0][13:]})
    print(payload)
    try:
        requests.post(SERVER, json=payload, timeout=2)
    except Exception:
        pass  # server down, ignore

    time.sleep(1)
```
If the server is running certain services that should be monitored, add the full service name into the services list.

Configure the virtual environment.  You may need to install the python pip and/or virtual environment packages.
```
cd /metrics-agent
python3 -m venv .venv
source .venv/bin/activate
pip install psutil requests
```

Setup the metrics-agent service.  ```sudo nano /etc/systemd/system/metrics-agent.service```
```
[Unit]
Description=Server Metrics Agent
After=multi-user.target

[Service]
User=root
WorkingDirectory=/metrics-agent
ExecStart=sudo /metrics-agent/.venv/bin/python3 /metrics-agent/metrics_agent.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
Ensure that the WorkingDirectory and ExecStart lines match the location of the script and virtual environment

Finally,
```
sudo systemctl enable metrics-agent
sudo systemctl start metrics-agent
```

The server is now sending information to the CIF status page.  If status.cif.rochester.edu does not display your new server, either wait until midnight when it restarts and pulls the latest information from DNS or manually restart it with ```sudo systemctl restart server-monitor``` on the proper server

