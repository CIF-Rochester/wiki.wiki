This guide describes how to install and configure an IPA client on a server for authentication. All commands on this page are to be run on the server/computer where the IPA client is being installed, unless specifically noted otherwise.

# Installing the IPA Client

## Ubuntu Server 20.04

Run `sudo apt-get install freeipa-client` and wait for it to finish. If a large prompt is shown asking for a default kerberos realm, leave it blank and press `<Enter>` on the OK button.

## Ubuntu Desktop 22.04

Run `sudo apt-get install freeipa-client` and wait for it to finish. If a large prompt is shown asking for a default kerberos realm, leave it blank and press `<Enter>` on the OK button.

Follow the steps for configuring the IPA client. This should already have set up logins correctly. Next, reconfigure the system so that IPA users can run snap programs (next section).

### Allow Snap Programs to be Run by IPA Users

Apparmor needs to be configured so that IPA users can run snap programs (by default, you can only run snap packages if your home directory is `/home/<username>` because snap is the worst). The steps for this are:

1. Run `sudo dpkg-reconfigure apparmor`, then enter `/home/ipa/` in the textbox (with the slash at the end).

2. Delete the cache and reboot: `sudo rm -f /etc/apparmor.d/cache/* /var/cache/apparmor/snap.*` and `sudo reboot`.

If this doesn't work, try running a snap program from the terminal and search the error message. Firefox is a good one to try.

# Configuring the IPA Client

1. Add a host in [[Citadel]] for the server: Go to Identity > Hosts then click Add. Set the host name to the name of the server, set DNS Zone to `*.cif.rochester.edu`, and leave everything else blank.

2. Configure the hostname of the device with `hostnamectl set-hostname <server>.cif.rochester.edu`

3. Run the client installer:

```sh
sudo ipa-client-install --hostname=<server>.cif.rochester.edu --mkhomedir --server=citadel.cif.rochester.edu --domain=cif.rochester.edu --realm=CIF.ROCHESTER.EDU
```

When it asks about autodiscovery not working in this configuration, type `yes`. When it asks about configuring chrony with NTP or pool address, type `no`.

4. When prompted for "User authorized to enroll computers," sign in with your lab account (you must be an admin)

## Error: Host is already joined

If this error is seen, it means a system with the same name is already registered on [[Citadel]]. You should stop and consider why a server with the same name already exists. If you did not know about the previous server, consider changing the name of the new one.

Otherwise, if you want to **break** the old server's authentication (perhaps because it is no longer used or you are replacing it with new hardware/system), re-run the `ipa-client-install` command with the `--force-join` option added.

# Troubleshooting IPA Clients

In one instance, where a server was not able to authenticate IPA users. This was resolved by restarting the server.