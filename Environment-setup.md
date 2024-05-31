# Docker
1. Run `docker compose up`
2. Go to localhost/delta-site/ and install the WordPress installation and follow the [installation guide](https://developer.wordpress.org/advanced-administration/before-install/howto-install/)
3. Sign in to localhost/delta-site/wp-admin
4. Activate the delta theme under 'Appearence' -> 'Delta' -> 'Activate'.
5. Import the database from the master branch for the remainder of the theme information.
6. Flush the permalinks by opening 'Settings' -> 'Permalinks' -> 'Save changes'.

# Web server (Xampp)
1. Download clean WordPress installation from [wordpress.org](https://wordpress.org/download/).
2. Start Apache & MySQL in the Xampp control panel.
3. Extract the downloaded WordPress setup into your Xampp -> htdocs folder and rename the folder to 'delta-site'.
4. Go to localhost/delta-site/ and install the WordPress installation and follow the [installation guide](https://developer.wordpress.org/advanced-administration/before-install/howto-install/)
5. Sign in to localhost/delta-site/wp-admin
6. Activate the delta theme under 'Appearence' -> 'Delta' -> 'Activate'.
7. Import the database from the master branch for the remainder of the theme information.
8. Flush the permalinks by opening 'Settings' -> 'Permalinks' -> 'Save changes'.

Following these steps, you should be good to go! Make sure to keep the original repository up-to-date and happy programming! 