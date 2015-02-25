# Welcome to the web-chess wiki!

## Setup
If you want to set up WebChess on your local machine, follow these steps:  
1. Set up a webserver (e.g. Apache), MySQL and PHP. You need to enable the PDO and MySQL modules for PHP.  
2. Clone this repository  
3. Create a database called webchess  
4. Create a user called webchess. (for password see include/config.php). This user only needs rights to UPDATE, DELETE, INSERT and SELECT in webchess.  
If you want to use an existing user, you have to change include/config.php accordingly.  
5. For setting up the tables see webchess.sql  