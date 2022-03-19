Hal is the card reader access control server. It runs [Cerberus Access Control](https://github.com/CIF-Rochester/CerberusAccessControl) and is connected to the card reader.

## Hardware

Component | Specs
--- | ---
CPU | TODO
Cores/Threads | TODO
RAM | 1x4GB DDR3
Storage | 1x500GB HDD
IPs | enp7s0:`***.***.220.9`
GPU | None
OS | Ubuntu Server 21.04
PSU Count | x1

## Management

Login to the `cifadmin` account using the `cif-service-acc` password.

## Deployment

OpenJDK 8 is installed on the server.

A GitHub deploy key for the [Cerberus Access Control](https://github.com/CIF-Rochester/CerberusAccessControl) repo exists for the root user on Hal. This is used to clone the repo.

### Deploying a New Version of Cerberus

1. Log in to Hal, `sudo -i` as root
2. `cd ~/CerberusAccessControl`
3. `git pull origin master`
4. `export PATH=/opt/gradle/latest/bin:${PATH}` (A bit of a hack, the gradle wrapper isn't properly included with Cerberus currently, installed on Hal is version 6.5)
5. `gradle build`
6. Edit `~/CerberusAccessControl/cerberus.properties` if needed
7. Run with `java -jar ~/CerberusAccessControl/build/libs/cerberus-1.3.jar -c ~/CerberusAccessControl/cerberus.properties`

A systemd unit, named `cerberus`, manages the Cerberus program. Its unit file, located at `/etc/systemd/system/cerberus.service` is:

```service
[Unit]
Description=Cerberus Card Reader Server

Wants=network.target
After=syslog.target network-online.target

[Service]
Type=simple
ExecStart=/root/CerberusAccessControl/start.sh
Restart=on-failure
RestartSec=10
KillMode=control-group

[Install]
WantedBy=multi-user.target
```

## Cerberus Configuration

A modified version of the example config from the repo is stored in`~/CerberusAccessControl/cerberus.properties`:

* LDAP Host points to [[Citadel]]
* LDAPBindDN uid is `cerberus`
* LDAPPassword is the `cif-cerberus` password

Everything else can be left unmodified.
