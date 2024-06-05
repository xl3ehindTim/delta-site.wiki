The website contains a few images which are static. These include the hero images for the pages, team photo and workplace. To efficiently change these if need be we make use of the builtin Media functionality from WordPress. 

You can change one of these static images by finding the corresponding image, removing it, and uploading it with the exact same file name. Find your image in the reference list below!

Static image reference list:
- home-hero: Home page hero
- about-hero: About page hero
- projects-hero: Projects page hero
- delta-team-photo: Delta team photo
- workplace: Workplace
- activity-image-{1 to 6}: Activity photos

For future additions keep in mind that you need to use the `get_attachment_url_by_slug(slug)` function to get the image based on the slug.