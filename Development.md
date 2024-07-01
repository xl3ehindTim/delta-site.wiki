Hey there, nice that you got the environment setup! Now let's get started.

You can find the codebase in the `wp-content/themes/delta-child` folder. This includes the following default files:
- `functions.php`: This file contains all global functions for the theme. This includes loading bootstrap and other CSS or JavaScript files. Finally some custom built functions like `get_attachment_url_by_slug` are created here so that they can be used throughout the codebase.
- `index.php`: This is the homepage by default. 
- `style.css`: The custom styles used throughout the theme which are not bootstrap related.
- `page-projects.php`: The projects page which leverages `WP_Query` to show the custom post types from Advanced Custom Fields.
- `single-projects.php`: The detailed projects file. 

Do you want to add a new page? Look at [adding pages](wiki/Adding-pages). 

If you want to add new data to the WordPress CMS take a look at [Advanced Custom Fields](https://www.advancedcustomfields.com/). 