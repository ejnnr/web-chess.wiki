# Developer Setup
Only follow these steps if you want to contribute to web-chess.

0. Setup Apache, PHP and MySQL if you haven't already
1. Clone the repository
2. Set up your configuration file: config/config.php is a symlink to config/config.sample.php by default. If you want to change your configuration, copy config/conifg.sample.php to config/config.php and edit whatever you want in there. See [isse 11](https://github.com/jupiter24/web-chess/issues/11) for reasons behind this.
3. Create a MySQL database for web-chess
4. (optional) Create a user called webchess and give it access to the database you just created (you can also use a pre-existing user if you want)
5. Enter your database conifguration into config/config.php
6. Setup the necessary database tables for web-chess. If you are using phpMyAdmin, you can simply go into the newly created database, select "Import" and select webchess.sql from the reporitory to set up the tables in the database. If you use another interface, just look into the webchess.sql file to see which tables you have to create.
7. (optional) Install composer (http://getcomposer.org). You only need to do that if you are developing or testing the backend. If you are only a frontend developer, skip this step.
8. (only if you didn\t skip step 7) run 'composer install' in your local repository's root directory to install phpunit and phpdocumentor

NOTE: If you have installed phpunit and phpdoc already globally, there's no need to install them again as described in steps 7 and 8. Composer is only used for convenience.