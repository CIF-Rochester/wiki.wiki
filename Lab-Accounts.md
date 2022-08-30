Anytime that someone wants to have an account on CIF's computers or they want card access to the Lab, they will need an IPA account on [[Citadel]].

## Creating an Account

Before creating an account, you will need the person's first and last name, netID, student ID, and their LCC number. The LCC number can be found in the top left corner of their university ID (should be a 2 digit number that is 11 or greater).

To create the account, navigate to `citadel.cif.rochester.edu` in your browser of choice. Depending on the browser (Firefox & possibly others do not have this issue), you may be prompted with a pop up asking for a username and password. Escape the popup, and the site proper will load. Enter your login credentials (netID + whatever password you set).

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

Press `Add and Edit`. Under `Employee Information`, fill in student ID number as Employee Number and LCC as Employee Type. At this point, the account will be able to use the card reader, but will not have a very useful account beyond that. One thing to note is that the first time the person logs in, it will request them to change their temporary password. Please have them do this as soon as possible.

Go to the `User Groups` tab. Add the person to the applicable user groups using the `add` button.

## User Groups
There are 9 user groups. Below is a table containing their names and uses.
| Group Name | Description |
---|---
admins | Full admin access to all systems, required to add new users to IPA server.
users | Basic user privileges, everyone is a part of this user group.
cif_board | For Board Members. Grants sudo access.
cif_associate_members | For Associate Members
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
Associate Member | cif_associate_members, users
Non-Member | cif_guest_accounts, users

Note that the `admins` and `cif_trusted_users` groups are given SSH access to all hosts. `cif_full_members` and `cif_associate_members` are given SSH access to "public" machines (see [[Citadel]] for how to configure this).

## Updating an account with a new LCC number

Should one's university ID need to be replaced for any reason, their LCC will increase by 1. In order to update the account so that the card reader will work, navigate to `citadel.cif.rochester.edu` and login (beware of escaping the login popup to make the rest of the page load). On the user settings page you land on, scroll down to `Employee Details` at the bottom of the page and update the field marked `Employee Type`. Once this is done, save your changes and your card should be working again. This operation does not need a tech director to complete.

## Retiring an Account

If an account is to be turned off for any reason (the most common of which is that the person graduated), open the account and click `Actions`. One of the drop down options is to disable the account. Accounts are disabled rather than deleted to prevent someone trying to get a new account when a prior one was disabled (perhaps for violating the TOS for the lab).

