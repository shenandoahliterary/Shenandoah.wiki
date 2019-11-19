If you receive the following error type:

`Error: “/usr/local/cpanel/3rdparty/bin/git” reported error code “1” when it ended: error: Your local changes to the following files would be overwritten by merge: header.php page-issues.bak.php page-issues.php template-parts/content-toc.php Please commit your changes or stash them before you merge. Aborting`

You likely made changes directly to the files on the server without committing those to git. 

From the terminal window on the server: if the local changes can be ignored (since they will be overwritten by the pull from GitHub), you can reset git:

`git reset --hard`

**Caution**: Do not do this unless you are absolutely sure you know what you are doing.