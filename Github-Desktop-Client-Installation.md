# Overview
This wiki page will guide the user through the GitHub Desktop installation process and open the **Wordpress** project files.

# Technical Requirements
Windows/Mac/Linux Computer

GitHub Desktop Client

Xampp/Mamp or other Apache/SQL server 

# Installation Links
GitHub Desktop Client: https://desktop.github.com/

Xampp: https://www.apachefriends.org/index.html

Mamp: https://www.mamp.info/en/

# Installation Instructions

1. Open GitHub Desktop Client and [clone repository](https://github.com/NinaTanneberger/studio3)
2. Direct the clone to your server installation folder ie: htdocs `xampp/htdocs/GitHub/studio3`. It must be in a parent folder named `GitHub`.
3. Open your base file path: `htdocs/GitHub/studio3/wordpress`. There you will find all the files for the wordpress project including your config settings.
4. Go to your localhost server and run the project:`http://localhost/GitHub/studio3/wordpress/`
5. If the page fails to load or you have database issues, refer to the troubleshooting section.

# User Guide
From GitHub Desktop Client you can:

* Clone a repository
* Push and pull repositories
* Make pull requests
* View code changes
* View commits
* View and edit code

### Syncing With GitHub
_Once you have installed your repository to your htdocs folder, you will need to continually update it for file changes and extension installs. Every time you open the project, make sure you pull the latest updates from GitHub._

### To do so you must follow these steps:
1. Open GitHub Desktop Client (GDC) and navigate to the repository ( in our case - studio3)
2. When you open it you will need to pull/fetch the latest update from the origin (Github online)
You can do this three ways =
* `Ctrl` + `Shift` + `P`
* In the menu bar click `Repository` then `Pull`
* Click the button `Fetch Origin` just under the menu bar
3. Now that you have updated your files, you can also add files to the repository
4. Let's say you want to upload an image to the folder `images`. Navigate to the picture you want, copy it, then navigate to the `images` folder within the repository and paste it there. Once it is in the folder it will update on GDC because it sits on the server. 
5. Now to push it to the repository so that it syncs with the project =
* Check the file in the list on the left sidebar. You will notice you cannot click `commit to master` until you have added a summary. So add a summary then click `Commit to master`. Now it is uploaded to the repository and other users can pull the file from there
6. You can commit to other branches simply by changing which branch you are on
7. You can do a `pull request` as well to look at which files have been recently changed
8. Once all extensions are installed and working - branches will be created to keep the master branch clean

A full guide can be found [here ](https://help.github.com/desktop/)

# Troubleshooting Guide:
If you have problems with the GitHub push it can be related to your wordpress setup. You may need to manually install the files. In order to run wordpress, refer to [this guide](https://github.com/NinaTanneberger/studio3/wiki/Wordpress-Installation).

# Known Issues
At the time of this wiki (8/2/19) no other devices have attempted to connect to the repository. This will be updated once a test has been run to locate bugs and fixes.

# License

MediaWiki: Creative Commons Attribution-ShareAlike License.

Github: Creative Commons Attribution license. End-User License Agreement.

Xampp: GNU General Public Licence.

Mamp: GNU General Public Licence.

Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0).

***
### Author
_Nina Tanneberger 2018_