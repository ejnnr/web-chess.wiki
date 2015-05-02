# Developer Setup
Only follow these steps if you want to contribute to web-chess.

0.  Setup Apache, PHP and MySQL if you haven't already
1.  Make sure you have the xsl php extension enabled
2.  Clone the repository
3.  Create a MySQL database for web-chess
4.  (optional) Create a user called webchess and give it access to the database you just created (you can also use a pre-existing user if you want)
5.  Install composer (http://getcomposer.org)
6.  run `composer install` in your projects root directory
7.  make sure apache has writing access to storage/ and vendor/
8.  copy .env.example to .env and enter your MySQL credentials there
9.  run `php artisan key:generate` in your project root
10. run `php artisan migrate:install`
11. run `php artisan migrate` in your project root
12. install nodejs (https://nodejs.org/)
13. run `npm install --global bower` (you might need sudo)
14. run `npm install --global gulp`
15. run `bower install` in your project root
