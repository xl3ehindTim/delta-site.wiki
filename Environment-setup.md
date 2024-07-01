Keep in mind that you will not have any of the images after setup since they are not part of the repository as they are interchangable on the production environment as well. Refer to [changing static images](wiki/Changing-static-images) to understand how you can add key images.

# Docker
1. Copy the `.env.example` file to `.env` and add the variables.
2. Run `docker compose up -d`
3. Go to [localhost/](http://localhost/), select a language and fill in the installation form.
4. Select the wordpress database
5. Import the database from the master branch (install.sql.zip) for the theme information using [phpmyadmin](http://localhost:1337).
6. Sign in to the WordPress admin panel at [localhost/wp-admin](http://localhost/wp-admin)
7. Activate the delta theme under `Appearence` -> `Delta` -> `Activate`.

# Web server (Xampp)
1. Download clean WordPress installation from [wordpress.org](https://wordpress.org/download/).
2. Start Apache & MySQL in the Xampp control panel.
3. Extract the downloaded WordPress setup into your local `Xampp` -> `htdocs` folder.
4. Go to [localhost/](http://localhost/) and install the WordPress installation and follow the [installation guide](https://developer.wordpress.org/advanced-administration/before-install/howto-install/)
5. Sign in to the WordPress admin panel at [localhost/wp-admin](http://localhost/wp-admin)
6. Activate the delta theme under `Appearence` -> `Delta` -> `Activate`.
7. Import the database from the master branch for the remainder of the theme information at [localhost/wp-admin](http://localhost/wp-admin) -> `database name` -> import.
8. Flush the permalinks by opening `Settings` -> `Permalinks` -> `Save changes`.

Following these steps, you should be good to go! Make sure to keep the original repository up-to-date and happy programming! Take a look at [development](wiki/Development) for more information!