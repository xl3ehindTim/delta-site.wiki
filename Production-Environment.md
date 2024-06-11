The production environment is hosted on Direct Admin platform that hosts a PHP server. 
To deploy the environment, you can use FTP to connect to the platform and upload the WordPress files.

## Installation

1. Configure the database on the Direct Admin platform.
2. Download the latest WordPress files.
3. Configure the ``wp-config.php`` file with the previous configured database, username and password. 
4. Connect with plain FTP to the Direct Admin platform. (insecure) 
5. Upload the WordPress files.
6. Go to the website and follow the WordPress Setup
7. Download the `wp-contents` and  `install.sql.zip` folder from the main branch.
8. Copy the folder to the webserver by FTP.
9. Go to the `phpmyadmin` portal of the webserver.
10. Import  `install.sql.zip` into the WordPress database.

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

