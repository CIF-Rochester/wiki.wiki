# Website Management (new)
Between F2025 and S2026, CIF's website was completely re-done, put on a new server, and consequently reordered to make it "ever better" (Meliora, if you will).  This work was, of course, long and arduous, but overall worth it, considering the state of the previous website (It had been 10 years since the last redesign (And, it was built for 4:3 screens!), and the state of the hardware it was running on (A VM running CentOS 8, using an even older version of PHP, since updating it would break things).  

The website still uses Wordpress as a CMS.  Though some of us here at CIF have... opinions on this particular piece of software, it remains to be the best thing for the job.  


## Accessing the Website
CIF's website is accessible throughout the wider internet, though some crucial parts are not.  It is equipped with a few things to ease the workload of the website on the server it's presently running on ([[zeta]]).  Namely, it has a cache plugin (LiteSpeed Cache), Fail2ban integration, and restrictions on where you can administer the website from.  This means a few things in practice, namely that a series of failed attempts at logging into the website are logged to /var/log/auth.log, and that you cannot log into wordpress to edit anything from outside the university network.

Of course, this means that you must either submit edits to the website from on the university campus (whilst connected to ur_connected, ResNet, from the CIF lab, or from any other computer connected to the University network), or whilst connected to the university VPN.  

### Managing the website
To manage the website, the the webmaster (Or, for that matter, any other individuals who may have to interact with the website, such as Tech Directors or SysAdmins) will need an account in Wordpress.  To do this, go to Users, then add user.  Their username should be the same as their CIF username, and their E-Mail set to be their school given E-Mail.  Make sure to set their name to the name they wish to go by publically, for it will be displayed on the website whenever they make a post.  You can set their roles based on what they will be doing with the website.  Most people need only be an editor, though if additional access is needed, it can be granted as need be.  

The standard cifadmin also has an account, though its usage should be avoided, instead only being used for emergency purposes.  

People with permissions can login from https://cif.rochester.edu/login or https://cif.rochester.edu/wp-login.php.  (They both redirect to the same place).  From there, they can do most tasks relating to the administration of the website that they need do.  

When a member's account is no longer necessary on the website, you should set their role to "None", rather than deleting it.  This allows all posts that they made to stay in their name, whilst also disabling the account.  It makes things look prettier, and attributes the proper things to the proper people.  

## Posting Announcements.  
Announcements can be posted on the CIF website!  (And, indeed they should be!)   They show up at the bottom of the page, if you scroll down past the E-Mail sign-up.  Generally speaking, make sure that the titles and descriptions and short, yet descriptive, and, if for an event, include the date, time and place the event is occurring.  

To post an announcement, go to "posts", then add post.  Things here should automatically go to the "announcements" section of the website, without any other finagling.  (As the kids say, this is ideal).  

## Adding a redirect
The new website uses the same plugin for redirections as the previous iteration, so this is inherited.  
If you want to setup a redirect (for example, `cif.rochester.edu/wiki`) then:
* Go to Tools &rarr; Redirection
* Select `Add New`
* Under `Source URL`, put what will appear after the slash. In the above example, that is `wiki`.
* Under `URL Options` select `Ignore case` unless you have something special in mind.
* In `Target URL` enter the destination address and click `Add Redirect`.
We use a couple of these redirects, namely to the discord server, the aup, and the constitution.  

## Posting Meeting minutes
Please post meeting minutes!  

This system is extremely different than the previous iteration, for a number of reasons.  Namely the previous iteration was cobbled together over many years.  Minutes prior to 2019 placed minutes in raw HTML form in various parts of a large SQL database that needed to be parsed by way of a series of bash scripts.  Minutes post 2019 had to be scraped directly from the client-side HTML of the website (Save for those that were google drive links).  Board felt it pertinent to ensure these records were preserved, so the painstaking effort was made to convert all of these old minutes to either HTML or PDFs for both record keeping, and for the website.  

As a result of all of these efforts (some of my glorious PHP, and some glorious PHP from StackOverflow, which is listed as a plugin on the website), each meeting is its own file located on [[zeta]], located in "/srv/www/wordpress/Minutes/".  Here, files are split up into either "Board Minutes" or "Floor Minutes", depending on their contents, then split into the year, and whether or not it is in the spring or fall.  

So, for example, Board Minutes for S2026 would be placed in "/srv/www/wordpress/Minutes/Board\ Minutes/2026/Spring/"

As of late, the CIF Tech Staff and CIF board have reached the conclusion that uploading PDFs of the Minutes already taken during meetings is an ideal method of displaying this information.  Doing this is not terribly difficult, though does presently involve scp-ing files onto [[zeta]] and ssh-ing into it, from a computer on the 220-vlan.  My general process is to scp the file onto [[Zeta]] (Into a users home directory), rename it according to the conventions of the previous notes, then move it to the proper place as mentioned above.  An example of the proper name of a file, and the proper location can be seen below

'/srv/www/wordpress/Minutes/Board Minutes/2026/Spring/Board_Meeting_Minutes_-_April_5.pdf'

Importantly, the name and location of the file are important, since these are what are displayed to the user on the website.  

There are more user-intuitive methods to do this, which can be integrated in the future, should the feature be requested.  Future tech directors are further advised to pretty up the wonderful concoction of PHP plugin, to make things display a bit better on the website.  Web design (or web development for that matter) are very much not my forte, though they could be yours!  : )




# Old Information that is kind of... useful sometimes?  
The information past this point in time is in reference to the previous iteration of the website, which was hosted on [[Omega]].  I kept it just in case, but much of it is of limited use nowadays.  

## Managing the Website
To manage the website, the webmaster will need an account in WordPress. They can be given one by going to User &rarr; Add New. Be sure to enter their first and last name, as this will be displayed on the website when they post announcements. Set role based on the access required: anyone that is managing only content should be set to editor, while anyone that is doing more will need more permissions.

The webmaster can then log into WordPress from https://cif.rochester.edu/wp-login.php

When a member's account is no longer necessary, set their role to `None` rather than deleting it. This allows all posts they made to stay in their name while also disabling the account.

## Posting Meeting Minutes
The CIF website contains an archive of meeting minutes. In the WordPress admin area, go to Board (or Floor) Minutes &rarr; Add New to post new minutes.
* In the sidebar, set the "Published on" date to the date that the minutes are for.
* Don't add a title, one will automatically be generated from the date the minutes are for.
* You can safely copy and paste the minutes into the editor, but please ensure that they are marked up nicely.

## Posting Announcements
The webmaster is required to post short announcements for upcoming events on the CIF website. Some points to keep in mind:
* Post the title of the event
* Say when the event is and at what time
* Give an idea of what will happen at the event
* Mention where the event is happening

## Adding a redirect
If you want to setup a redirect (for example, `cif.rochester.edu/wiki`) then:
* Go to Tools &rarr; Redirection
* Select `Add New`
* Under `Source URL`, put what will appear after the slash. In the above example, that is `wiki`.
* Under `URL Options` select `Ignore case` unless you have something special in mind.
* In `Target URL` enter the destination address and click `Add Redirect`.