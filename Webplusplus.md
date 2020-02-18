## Information
* IP = `###.###.220.186`
* Purpose = Development web server
* Kerberized logins = Yes
* AFS client = Yes
* Model = Apple Xserve G5
* Memory = 1GB 
* OS = Debian 7.4
* Architecture = ppc64


Webplusplus was CIF's development web server running on comparable hardware to While the [Webmaster Duties](Web1]].) do not require development of Webplusplus, they may still want to work on it.

It appears that Webplusplus was decommissioned when Web1 was migrated from an Apple Xserve G5 to that !@#$ Dell PowerEdge 2850 (and its stupid RAID controller!), though we don't know that for sure. Either way, it no longer exists.

## Developing on Webplusplus
### Developer Account Setup
All developer accounts should be members of the <tt>www-data</tt> group in order to modify files in <tt>/var/www/</tt> without sudo permissions. They should also be in the <tt>sudo</tt> group if they need sudo permissions. Give the permissions with the following: <code>adduser USER_NAME www-data</code> and <code>adduser USER_NAME sudo</code>

All developers should ensure that their Git commits will reflect their name and email address. Otherwise commits will not be attributed properly in the Git logs and on GitHub. The <tt>--global</tt> flag tells it to write to <tt>~/.gitconfig</tt> instead of looking for a config file in the local repository.
<pre>git config --global user.email "user@example.com"
git config --global user.name "Full Name"</pre></code>

### Making Changes Go Live
When work is completed on Webplusplus, it should be tested in Internet Explorer 7+, Firefox, Chrome, Safari, and possibly Opera on OS X and Windows (where applicable) to ensure that the changes are functional cross-browser. Once this has been confirmed, changes should be merged to the <tt>develop</tt> branch (if working on a branch for the changes to be made, like a responsible person) and then merged into <tt>master</tt> and pushed to the repository. Be sure to switch back to the <tt>develop</tt> branch after pushing <tt>master</tt>!
<pre>git checkout master
git merge develop
git push origin master
git checkout develop</pre></code>

Changes will then need to be pulled onto This can be done by running <code>git pull origin master</code> on [Web1](Web1) from the <tt>/var/www/</tt> directory.

## Swapping to Production
Swapping Webplusplus to be our production server should be done sparingly and only when [[web1]] needs to go down for significant maintenance or experiences hardware issues. If swapping Webplusplus to production is necessary, follow these steps:

* Copy the <tt>wp-content/uploads/</tt> directory from where WordPress is located on [[web1]] to the equivalent directory on Webplusplus.
* Ensure that <tt>wp-content/plugins/</tt> has the same plugins that are present in that directory on [[web1]].
* <tt>wp-content/themes/cif/theme-config.php</tt>: Change the values of <tt>THEME_DEBUG</tt> and <tt>USE_DEBUG_CONSTANTS</tt> to be <code>false</code>.
* <tt>panel/panel-config.php</tt>: Change the value of <tt>PANEL_URL</tt> to use the <tt>cif.rochester.edu</tt> domain instead of the <tt>webplusplus</tt> subdomain.
* <tt>/etc/apache2/sites-available/default</tt>: Change the values of <tt>ServerName</tt> and the <tt>Redirect</tt> line to use the <tt>cif.rochester.edu</tt> domain instead of the <tt>webplusplus</tt> subdomain.
* <tt>/etc/apache2/sites-available/default-ssl</tt>: Change the value of <tt>ServerName</tt> to use the <tt>cif.rochester.edu</tt> domain instead of the <tt>webplusplus</tt> subdomain.
* <tt>/etc/apache2/sites-available/panel</tt>: Change all <tt>WebAuthReturnURL</tt> lines to use the <tt>cif.rochester.edu</tt> domain instead of the <tt>webplusplus</tt> subdomain.
* Import the WordPress database from [[On [[web1]](web1]].), run <code>mysqldump -u wordpress -p wordpress > wordpress.sql</code> to dump the database as the <tt>wordpress</tt> MySQL user. Then move this file to Webplusplus and run <code>mysql -u root -p wordpress < wordpress.sql</code> to import it as the <tt>root</tt> MySQL user. The database dump should then be deleted.
* Restart Apache on Webplusplus with <code>service apache2 restart</code>.
* Give Webplusplus an IP address in the lower half for the time being so that it is visible off campus. Edit <tt>/etc/network/interfaces</tt> to have Webplusplus pull its new IP address. Finally, update the DNS records in [[Labmaster]] to make <tt>www</tt> alias to Webplusplus and to change the non-[[web1]] entry with [[web1]]'s IP address (the entry with <tt>cif.rochester.edu</tt> as its FQDN) to point to Webplusplus.
* Restart the machine to restart the network interface with <code>reboot</code>.

To switch Webplusplus back to development, revert the changes made in the above steps. Webplusplus's original IP address was <tt>###.###.220.186</tt>

After swapping to or from production, some things in WordPress may need to be updated.
* If the events calendar is not updating correctly, go to Settings &rarr; Google Calendar Events and click Refresh on the CIF Events feed. This will reset the events cache.

## Swapping to Development
Webplusplus was set up with a database dump from [[Web1]]. To have WordPress use links to <tt>webplusplus.cif.rochester.edu</tt> instead of <tt>cif.rochester.edu</tt>, the database records will need to be updated. Log into the MySQL console with <code>mysql -u wordpress -p wordpress</code> and run the following:

<pre>UPDATE cifpipes_options SET option_value=replace(option_value, 'https://cif.rochester.edu', 'https://webplusplus.cif.rochester.edu') WHERE option_name='home' OR option_name='siteurl';
UPDATE cifpipes_posts SET guid=replace(guid, 'https://cif.rochester.edu','https://webplusplus.cif.rochester.edu');
UPDATE cifpipes_posts SET post_content=replace(post_content, 'https://cif.rochester.edu', 'https://webplusplus.cif.rochester.edu');
UPDATE cifpipes_postmeta SET meta_value=replace(meta_value, 'https://cif.rochester.edu','https://webplusplus.cif.rochester.edu');</pre></code>

## Setup
Webplusplus should be set up following the same steps as [[Web1#Setup]], with the exception of these considerations:
* Web Server Setup
  * Default VirtualHost
    * The <tt>ServerName</tt> line should be <code>ServerName webplusplus.cif.rochester.edu</code>
    * The <tt>Redirect</tt> line should be <code>Redirect permanent / https://webplusplus.cif.rochester.edu/</code>
  * SSL VirtualHost
    * The <tt>ServerName</tt> line should be <code>ServerName webplusplus.cif.rochester.edu</code>
  * Panel VirtualHost
    * The <tt>WebAuthReturnURL</tt> line under <code><Location /panel/logout.php></code> should be <code>WebAuthReturnURL https://webplusplus.cif.rochester.edu/panel</code>
    * The <tt>WebAuthReturnURL</tt> line under <code><Location /panel/adduser.php></code> should be <code>WebAuthReturnURL https://webplusplus.cif.rochester.edu/panel/adduser.php</code>

### Webplusplus Specific Setup

On Webplusplus, the <tt>develop</tt> branch of the GitHub repo should be used for development. Switch to the <tt>develop</tt> branch and pull it.
<pre> git checkout -b develop
 git pull origin develop

</pre>SASS and Compass will be necessary for compiling the stylesheets. Install them with

<pre> sudo apt-get install ruby-sass ruby-compass
