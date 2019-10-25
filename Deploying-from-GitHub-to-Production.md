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

You may want to verify the creation of the theme directory via the file manager. 

## Configuring the deployment

Now that you have successfully cloned the theme from GitHub to the server, you need to setup the process through which you will pull the updates from GitHub to the server.

On the Git Version Control page in cPanel, there is a "manage" button next to the listing of each repository.

* Select the manage button for the repository
* Select the tab labeled Pull or Deploy
* Select the button Update from Remote

If all goes well, a green-colored box will display on the Git Version Control page of cPanel with a message that indicates success. If not, troubleshoot the error message. 



