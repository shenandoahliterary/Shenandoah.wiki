The Peak is a series of occasional postings by Shen that falls outside the regular issues. 

Each issue of Shen features 3 articles from The Peak. These articles are first published on The Peak, and then redistributed onto the specific issue of Shen. The process for redistribution is handled through the FeedWordPress plugin, which provides "simple and flexible Atom/RSS syndication for WordPress". The menu must be activated for each new issue. Generally, this is one of the final steps before making the issue live.

After the plugin is activated, a menu option (Syndication) appears in the admin dashboard of the issue under development, e.g., issue 72.2.  

Go to the Syndication menu in the WP dashboard.

Add a syndicated source: use the URL for The Peak https://shenandoahliterary.org/thepeak/
Select the correct feed. (It's usually obvious which feed to select.) 


## How to indicate which posts from The Peak to syndicate to the new issue? 

I need to improve this process. For issue 72.2, I added a tag (72.2) to the posts on The Peak that should be syndicated. The plugin on 72.2 was then configured to only pull posts with the tag 72.2.

The posts are duplicated from The Peak into the current issue WP posts. The plugin does not make the features appear on the site. That is done via code in the toc. The code looks for posts with specific categories, and then pulls those categories into the features section of the TOC. If the features are not appearing on the TOC, then double check the categories listed in the code and make sure that those categories are assigned to the posts in the issue.

Manually create excerpt in syndicated post, include image link, and subheading. The subheading is the text that appears under the post in an h5 tag. Place an excerpt in a span with the class excerpt-text. I should find a way to improve the automation of the Peak. It's one of the more confusing aspects of publishing a new issue of Shenandoah.
