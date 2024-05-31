# Docker
1. Run `docker compose up`
2. Go to [localhost/](http://localhost/) and install the WordPress installation and follow the [installation guide](https://developer.wordpress.org/advanced-administration/before-install/howto-install/)
3. Sign in to the WordPress admin panel at [localhost/wp-admin](http://localhost/wp-admin)
4. Activate the delta theme under `Appearence` -> `Delta` -> `Activate`.
5. Flush the permalinks by opening `Settings` -> `Permalinks` -> `Save changes`.

# Web server (Xampp)
1. Download clean WordPress installation from [wordpress.org](https://wordpress.org/download/).
2. Start Apache & MySQL in the Xampp control panel.
3. Extract the downloaded WordPress setup into your local `Xampp` -> `htdocs` folder.
4. Go to [localhost/](http://localhost/) and install the WordPress installation and follow the [installation guide](https://developer.wordpress.org/advanced-administration/before-install/howto-install/)
5. Sign in to the WordPress admin panel at [localhost/wp-admin](http://localhost/wp-admin)
6. Activate the delta theme under `Appearence` -> `Delta` -> `Activate`.
7. Import the database from the master branch for the remainder of the theme information at [localhost/wp-admin](http://localhost/wp-admin) -> `database name` -> import.
8. Flush the permalinks by opening `Settings` -> `Permalinks` -> `Save changes`.

Following these steps, you should be good to go! Make sure to keep the original repository up-to-date and happy programming! 