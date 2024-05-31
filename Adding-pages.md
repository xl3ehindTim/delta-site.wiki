# Normal pages
To add new pages there are 2 steps to be taken. Firstly, in the WordPress admin interface under `Pages` you have to create a new page with the title which will be the URL slug, for example if you create a new page named ‘About’ the corresponding page will be at `/about` and the code file in the subtheme should be named `page-about.php`. 

# Post types
Custom post types automatically have corresponding page patterns. This means that if you create a post type called `projects` you can create a file called `single-projects.php` in the child theme and code your page.

To add a projects page you will need to follow the steps above.

If you want to persist these pages into the production environment it is advised to follow these steps locally, program your page, clone the master in the production environment and manually add the page to WordPress by following the first step of this guide.
