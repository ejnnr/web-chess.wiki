# Developer Setup
Only follow these steps if you want to contribute to web-chess.

0.  Setup Apache, PHP and MySQL if you haven't already
1.  Clone the repository
2.  Create a MySQL database for web-chess
3.  (optional) Create a user called webchess and give it access to the database you just created (you can also use a pre-existing user if you want)
4.  Install composer (http://getcomposer.org)
5.  run `composer install` in your projects root directory
6.  copy .env.example to .env and enter your MySQL credentials there
7.  run `php artisan key:generate` in your project root
8.  run `php artisan migrate:install`
9.  run `php artisan migrate` in your project root
10. install nodejs (https://nodejs.org/)
11. run `npm install --global bower` (you might need sudo)
12. run `npm install --global gulp`
13. run `bower install` in your project root