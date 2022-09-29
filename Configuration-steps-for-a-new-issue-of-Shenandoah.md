In WP Network Admin dashboard, create a new site:


All sites follow the same URL/permalink scheme:
shenandoahliterary.org/vol#issue#

Site title: 
Example: Shenandoah Volume 68, Number 1

In new site's dashboard: 
<br>Settings -> General <br>
* Remove default tagline
* Set timezone (why is this not set for all new sites by default to EST?)

Settings -> Reading<br>
* Set site to development, i.e., private. (Discourage...)

Posts -> Categories
<br>Need to add categories. Category IDs MUST be the same as required for the theme. VERY IMPORTANT. (10/19/21: Theme should not be using category_slug rather than IDs.)<br>
Rename Uncategorized should be renamed as Author Note, slug as author-note

During development, set site visibility to discourage search engines form indexing this site.

Settings -> Reading<br>
Set home page to static page. Create a page called 'home page'. Set that as the static page.
Remove sample pages and posts. 

Can there be a WP template when creating new WP network sites? There are a lot of settings to create every time a new issue is added.

Settings -> Discussion<br>
automatically close comments on articles older than 0 day (even though we're not using comments)<br>
click off any relative boxes

Set permalinks to post name.

Password protection for the site is enabled through the plugin *Password Protected Settings*. It is found under the plugin menu in the WP dashboard.  

Next step: Git: Deploying from GitHub to Production 


