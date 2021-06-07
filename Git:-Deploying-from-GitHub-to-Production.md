Theme files are deployed from GitHub to the production server. 

The theme for each issue is in the public_html/wp-content/themes directory.

Deployment is done via the Git Version Control option on cPanel, which is used to create and manage Git repositories. 

For a new issue:
## Cloning a theme

* From the cPanel Git Version Control page, select the create button.
* Clone the theme repository from GitHub. You will need to enter the URL for the remote repository, e.g., https://github.com/shenandoahliterary/ShenAleph691.git
* Enter the repository path, e.g., public_html/wp-content/themes/ShenAleph691
* Add a repository name, e.g., ShenAleph691. 
* Select the Create button to implement the actions.

You should verify the creation of the theme directory via the file manager. In the file manager, you also will need to change the permissions of the theme directory to 755 in order to avoid a later error.

## Activating the new theme in WP
Before any changes will be seen, the old theme must be replaced by the new theme. When cloning from an earlier ShenAleph theme to a new version, you must be sure to update the theme name in the style.css file.

For the theme to appear as an option within the site, you must network enable the new theme from the network admin panel of WP. The new theme will then be listed as an option under Appearance>Themes for the new site. You may now activate that theme as the live theme.

## Configuring the deployment

Now that you have successfully cloned the theme from GitHub to the server, you need to setup the process through which you will pull the updates from GitHub to the server.

On the Git Version Control page in cPanel, there is a "manage" button next to the listing of each repository.

* Select the manage button for the repository
* Select the tab labeled Pull or Deploy
* Select the button Update from Remote

If all goes well, a green-colored box will display on the Git Version Control page of cPanel with a message that indicates success. If not, troubleshoot the error message. 

## Troubleshooting

If the new theme deploys but no style is displayed, then the site is not displaying the CSS file appropriately. Your first inclination is to check the path, which will be correct. Be sure to check the permissions on the new directory. The permissions need to be 755.


