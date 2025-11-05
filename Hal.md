Hal is the card reader access control server. It runs [GateKeeper](https://github.com/CIF-Rochester/GateKeeper) and is connected to the card reader and the door strike.

## Hardware

Raspberry PI 3 Model B Rev 1.2

Component | Specs
--- | ---
CPU | BCM2835 (4) @ 1.2GHz
Cores/Threads | 2/4
RAM | 906MiB
Storage | 8GB MicroSD
IPs | eth0:`***.***.220.9`
GPU | None
OS | Ubuntu Server 20.04.6 aarch64
PSU Count | x1

### Electronics

**TODO** The circuitry to interact with the door strike is still WIP. A circuit diagram will be added here once it is completed.

## Management

Login with an admin-privileged CIF account.

## Configuration

Python 3.8 is installed on the server, along with our [GateKeeper](https://github.com/CIF-Rochester/GateKeeper) software for interacting with the card reader and door strike.

A crontab entry restarts GateKeeper every day at 03:00 AM, to work around a current issue with the software (https://github.com/CIF-Rochester/GateKeeper/issues/6)

### Deploying a New Version of GateKeeper

1. Log in to Hal, `sudo -i` as root
2. `cd ~/GateKeeper`
3. `git pull origin master`
4. Update the config in `config.cfg` if needed.
5. Restart the systemd service: `systemctl restart gatekeeper`

A systemd unit, named `gatekeeper`, manages the GateKeeper program. Its unit file, located at `/etc/systemd/system/gatekeeper.service` is:

```service
[Unit]
Description=GateKeeper Service
After=multi-user.target

[Service]
User=root
WorkingDirectory=/root/GateKeeper
ExecStart=/root/GateKeeper/.venv/bin/python3 /root/GateKeeper/main.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

In the event of an emergency, the GateKeeper directory also includes an ```emergency_unlock.py``` that temporarily unlocks the door when run.
### GateKeeper Configuration

A modified version of the example config from the repo is stored in`~/GateKeeper/config.cfg`:

* Credentials:
  * Host points to [[Citadel]]
  * Username is `gatekeeper`
  * Password is only stored on Hal. If it is lost, reset the password through Citadel using an admin account. *(Note: after resetting the password, log in as `gatekeeper` on Citadel and set the password again)*

* Strike:
  * Method is set to `pi`

* Reader:
  * Mode set to `rawkbd`
  * Device set to `/dev/input/by-id/usb-c216_0180-event-kbd`

Everything else can be left unmodified.

# History

## Cerberus Access Control Era

**Spring 2020 to Fall 2023**

During this time period, it runs [Cerberus Access Control](https://github.com/CIF-Rochester/CerberusAccessControl) and is connected to the card reader.

From Spring 2020 to mid summer 2020, Hal was a Mac Mini located on top of the filing cabinets in the hallway of the lab. During the summer, a flood killed the mac mini and it was replaced with a desktop computer.

It was later replaced with another desktop computer, in Fall 2023.

## Gatekeeper Era

**Fall 2023 to Now**

The physical card reader died and had to be replaced by a new card reader. Because of this, the control software had to be rewritten. So the desktop computer was replaced with a Raspberry Pi with extra electronics to interact with the door.