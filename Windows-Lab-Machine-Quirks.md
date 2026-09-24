One day, Illuminate decided it wanted to throw a fit.  This document exists to tell you how to fix it (And any other problems with the windows machines) if it happens again.  

# Reported Problems, 

## AD trust Connection failure.  
Upon attempting to log in with an account that had not been logged into Illuminate before, the following error occurred: `"The trust relationship between this Workstation and the primary domain failed"`

This happened once.  We know not why, only that it did.  The resolution was, however, somewhat simple.  

Log in as a cached admin user, or as the local `.\cifadmin`.  Once there, open up a powershell window as administrator.  Then, type out the following

```Test-ComputerSecureChannel -Verbose -Repair -Credential (Get-Credential)```

You will have to type out some admin credentials for labesquire.  (So, either `Administrator`, or your account if you are in the admin group).  
After this, it will report if it succeeds, You can test if this worked 