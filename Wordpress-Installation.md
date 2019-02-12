# Overview
This guide will inform the user how to install Wordpress if issues arise with [Github Clone](https://github.com/NinaTanneberger/studio3/wiki/Github-Desktop-Client-Installation).

# Technical Requirements
Windows/Mac/Linux Computer

Wordpress Files

Xampp/Mamp or other Apache/SQL server 

# Installation Links
Xampp: https://www.apachefriends.org/index.html

Mamp: https://www.mamp.info/en/

Wordpress: https://en-au.wordpress.org/download/

# Installation Instructions

1. Download and extract the folder `wordpress`. Add this to your `htdocs` folder within `xampp`. Ie: `C:/xampp/htdocs/wordpress`
2. Run from your local host: `http://localhost/GitHub/wordpress/` and follow the instructions there.
3. When I installed I received an error and could not install without some other details. See troubleshooting section.

# User Guide
From [this link](https://websitesetup.org/) you can find information on how to use Wordpress.

[Link](https://wordpress.com/create/) to Wordpress main website.

# Troubleshooting Guide
If you experience this [issue](https://github.com/NinaTanneberger/studio3/issues/15), follow these instructions:

1. Navigate to `http://localhost/phpmyadmin/server_databases.php` and create a new database. Name it "wordpress" and in the dropdown scroll up to "collation" and select that. Click create.
2. Navigate to your wordpress installation `C:/xampp/htdocs/wordpress` and open `wp-config-sample` in your text editor.
3. Change the following code: 

`define('DB_NAME', 'database_name_here');` to `define('DB_NAME', 'wordpress');`

`define('DB_USER', 'username_here');` to `define('DB_USER', 'root);`

`define('DB_PASSWORD', 'password_here');` to `define('DB_PASSWORD', 'password');` or `define('DB_PASSWORD', '')` _to have no password_

4. Then go to `File > Save As` and save it as a new name `wp-config.php`

5. Now run your localhost again `http://localhost/GitHub/wordpress/` and it will take you through the rest of the installation process.

# Known Issues
This has not been fully testing on multiple devices yet so more issues will likely be logged through the project. 

# License
Wordpress: GNU General Public License.

Github: Creative Commons Attribution license. End-User License Agreement.

Xampp: GNU General Public Licence.

Mamp: GNU General Public Licence.

Project: Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0).

***
### Author
_Nina Tanneberger 2019_