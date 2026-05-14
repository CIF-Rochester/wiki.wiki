Anytime that someone wants to have an account on CIF's computers or they want card access to the Lab, they will need an IPA account on [[Distress]] (And, by extension [[Malignity]], though if it is added to [[Distress]], this is automatic).  Furthermore, the user will need an Active Directory Account on [[LabEsquire]], if they wish to utilize the windows machines in the lab, which should be synced by way of http://portal.cif.rochester.edu.  

## Creating an Account (Through CIF's Discord bot)

Recently (between F2025-S2026), a modification to the discord bot was made to ease the making of various types of accounts (Lab Members, full Members, etc).  With the advent of the hybrid FreeIPA/AD system (And by proxy, more complication), and with an increase in all aspects of CIF Membership, it was decided to ease the creation of accounts for the CIF tech Staff.  

The way this is used in principle is fairly simple, though it does require the individual to which the account is being created for to have a discord account.  Accounts can still be made without the usage of Discord, through the method of the next heading.  

If you wish to make a user a full member of CIF (such as after an interview), simply use the `/member` command, such as `/member DiscordAccount`.  This will send the Discord account a phone-tree style DM conversation for them to fill out, like a form, with all the information needed to make an account.  The /member account then, after receiving the proper information, sets up a new account in [[Distress]] and [[LabEsquire]], allowing the usage of all CIF services.  It also puts them within the correct groups in all of those systems.  

If you wish to give a user a lab account (that is, to say, you wish to give them access to the lab, and to CIF services), use the `/lab-access` command, such as `/lab-access DiscordAccount`.  This has a very similar layout to the previous command, adds a new account to [[Distress]] and [[LabEsquire]], and places the user in the proper groups in all those systems.  

If you wish to remove someone as a member, you can use the `/remove-member` command, such as `/remove-member DiscordAccount`.  This will only work if there is a Discord Account linked to the appropriate account in FreeIPA.  As of S2026, I do not believe this has been updated to update accounts on [[LabEsquire]].  

At the end of each year, you can also use the `/update-members` command to automatically deactivate graduated individuals' accounts, and add them to the Alumni group.  At one point in time, this would also prompt graduating members to give us non-UR E-Mails, so they could be kept in the loop of various CIF Events in which were open to Alumni.  

## Creating an Account (Through FreeIPA's WebUI)

If an individual does not have a Discord account, you will have to add their account manually.  

Before creating an account, you will need the person's first and last name, netID, student ID, and their LCC number. The LCC number can be found in the top left corner of their university ID (should be a 2 digit number that is 11 or greater).

To create the account, navigate to `distress.cif.rochester.edu` in your browser of choice. Depending on the browser (Firefox & possibly others do not have this issue), you may be prompted with a pop up asking for a username and password. Escape the popup, and the site proper will load. Enter your login credentials (netID + whatever password you set).  FreeIPA, by default, uses a self-signed certificate, so your browser will likely prompt you with a warning related to this fact.  To get to the login screen aforementioned, simply accept the warning.  

Navigate to users, and press `add` (upper right). Fill in the following information:
| Field | Information |
---|---
User login | netID
First name | First name
Last name | Last name
Class | Year of graduation
No private group | leave unchecked
GID | `users`
New password | A temporary password
Verify password | Same password as above

Press `Add and Edit`.  Under `Employee Information`, fill in student ID number as Employee Number and LCC as Employee Type.  Finally, add the user's discord username as 'Street address'.  At this point, the account will be able to use the card reader, but will not have a very useful account beyond that. One thing to note is that the first time the person logs into FreeIPA's WebUI (or, to that extent attempts to SSH into any CIF server), it will request them to change their temporary password.

In order for users to change their password (both generally, and indeed from a temporary password), direct the user to http://portal.cif.rochester.edu, have them log in with their temporary password, then click "Change Password", and of course, change their password accordingly.  the user may also do this by way of FreeIPA's WebUI, or via SSH, though these methods are not preferred due to the relation between our FreeIPA-based system and our Active Directory Forest (i.e, FreeIPA and AD don't directly talk to each other, and act somewhat like independent systems.  Portal allows the passwords to be set the same on both systems, thereby syncing them)/  

Go to the `User Groups` tab. Add the person to the applicable user groups using the `add` button.

## User Groups
There are 9 user groups. Below is a table containing their names and uses.
| Group Name | Description |
---|---
admins | Full admin access to all systems, required to add new users to IPA server.
ipausers | Basic user privileges, everyone other than alumni is a part of this user group.
cif_board | For Board Members. Grants sudo access.
cif_full_members | For Full Members
cif_guest_accounts | For anyone not part of CIF with an account
cif_trusted_users | For sudo access to all computers
trust admins | Similar to `cif_trusted_users`
cif_services | For service accounts (Fake users/ computer accounts)

The recommended groups that each type of person should be in are:
| Status | User Groups |
---|---
Board | admins, cif_board, cif_full_members, trust admins, users
Sysadmin | cif_full_members, cif_trusted_users, trust admins, users (sometimes admins)
Full Member | cif_full_members, users
Non-Member | cif_guest_accounts, users

Note that the `admins` and `cif_trusted_users` groups are given SSH access to all hosts. `cif_full_members` and `cif_associate_members` are given SSH access to "public" machines (see [[distress]] (or [[citadel]], though this information may be slightly out-of-date) for how to configure this).

## Updating an account with a new LCC number

Should one's university ID need to be replaced for any reason, their LCC will increase by 1.  When this happens, and the user swipes into the lab, the card reader program automatically increases their LCC number by 1 within [[Distress]].  If, for whatever reason, this does not work, you will have to update this manually.  

To update the LCC number manually, navigate to `distress.cif.rochester.edu` and login (beware of escaping the login popup to make the rest of the page load). On the user settings page you land on, scroll down to `Employee Details` at the bottom of the page and update the field marked `Employee Type`. Once this is done, save your changes and your card should be working again. This operation does not need a tech director to complete.

## Retiring an Account

If an account is to be turned off for any reason (the most common of which is that the person graduated), open the account and click `Actions`. One of the drop down options is to disable the account. Accounts are disabled rather than deleted to prevent someone trying to get a new account when a prior one was disabled (perhaps for violating the TOS for the lab).

