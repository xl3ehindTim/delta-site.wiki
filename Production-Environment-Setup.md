The production environment is hosted on Direct Admin platform that hosts a PHP server. 
To deploy the environment, you can use FTP to connect to the platform and upload the WordPress files.

## Installation

1.	Set up the database on the Direct Admin platform. Create a database named delta_wordpress and an associated user with the same name.
2.	Download the latest version of WordPress from here.
3.	Edit the wp-config.php file with the previously configured database name, username, and password.
4.	Connect to the Direct Admin platform using plain FTP (insecure). Use Filezilla with the DirectAdmin user login credentials.
5.	Unzip the WordPress files and upload them to the public_html folder on the server via FTP.
6.	Visit the website and complete the WordPress setup. Choose English as the language and create a user named “delta”.
7.	Download the wp-contents and install.sql.zip files from the main branch.
8.	Use FTP to copy these files to the public_html folder on the web server.
9.	Access the phpMyAdmin portal on the web server.
10.	Import the install.sql.zip file into the WordPress database.
11.	Login into WordPress and activate the Delta theme in the Appearance tab.


## Troubleshoot
Here are some issue's we came across when implementing the Delta website for the first time.
### ERROR 406
**Problem/Error:** An appropriate representation of the requested resource could not be found on this server. 

This issue came forward when updating a project page. This was because the ModSecurity of the DirectAdmin was blocking our request, thinking it was `PHP Injection Attack: High-Risk PHP Function Call Found (933160)` . This also blocked us from uploading bigger files like mp4's.

**Solution:** We disabled ModSecurity because it would trigger after almost every action we did in the WordPress admin portal. 
### Header is Blue
**Problem/Error:** The header is not transparent.
This was randomly adjusted to blue without any knowledge of changing it. 

**Solution:** 
1. Go to WordPress admin portal.
2. Go to Appearance -> Themes.
3. Customize Delta.
4. Click Header Builder -> Hover over the header -> Edit this row.
5. Change the background color to transparent.

### Footer not implemented
**Problem/Error:** TODO BAS

**Solution:** TODO BAS

### Images not visible
**Problem/Error:** Images are not visible or are not present on web page.

**Solution:** Permanent delete the images/videos and reupload the files in media manager of WordPress with the same name, and if needed adjust the files in the project pages.

