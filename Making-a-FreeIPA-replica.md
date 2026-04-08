The process of making a FreeIPA replica is actually surprisingly easy, all things considered.  We should always have two servers handling FreeIPA authentication, one that is used as a primary, and one that is used as a secondary.  The secondary should never be directly interacted with, unless the primary dies, in which the secondary should be "promoted" to the primary, and a new secondary should be made.  

It's important to note that FreeIPA does not actually have a distinction between primaries and secondaries, and thusly does not have a way to "promote" server like that.  That much is handled by us via the command line.

## FreeIPA Replica Time : )  

First things first, install Rocky Linux 10 on the new server you wish to have as a Replica.  Please note that Rocky Linux 10 requires x86_64 v3 (A standard non-standard, I know).  If the computer you are trying to install is from like 2014 on, you should be all good to go. 

Once that's done, you need to install the correct packages.  
```
dnf install -y freeipa-server freeipa-server-dns
```

Once you've installed Rocky Linux, and the packages you need, you need to open up a few ports in the firewall on your primary FreeIPA server.  This is handled by firewalld on Rocky Linux
```
sudo firewall-cmd --permanent --add-service=freeipa-4
sudo firewall-cmd --reload
```

And, join the replica to the primary, making note to change the following command to fit your use case (Noteably, "replica.cif.rochester.edu" to the name of your new replica, "Primary.cif.rochester.edu to your primary FreeIPA server, and "Password" to the password used on your primary server for the admin account. 
```
ipa-replica-install --setup-dns --forwarder 1.1.1.1 --forwarder 1.0.0.1 --setup-ca --principal admin --admin-password "password" --hostname Replica.cif.rochester.edu --server Primary.cif.rochester.edu --domain cif.rochester.edu --force-join --skip-conncheck
```

## Promoting to a primary
By default, a replica does not have a DNA range for new accounts, so it will be unable to do so.  If you wish to promote a replica to a primary, all you need do is add one with the following command.  
```
sudo ipa-replica-manage dnarange-set distress.cif.rochester.edu 1436000000-1436199999
```
You shouldn't really have to do much more to promote a replica to a primary, just MAKE SURE TO ADD A NEW REPLICA WHEN YOU DO SO.  