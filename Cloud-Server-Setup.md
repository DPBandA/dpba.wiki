# System Administration
DPB&A websites and web applications are hosted on a cloud server with the Ubuntu operating system and managed with the [Webmin](https://webmin.com/index.html) system administration web application. Setup of Webmin on Debian based Linux operating systems such as Ubuntu can be found [here](https://webmin.com/deb.html).
# Apache Webserver
Install the Apache webserver using Webmin. Setup the required virtual servers. For example, create a server with Document root /var/www/html/main, Server Name srvr.dpbennett.com.jm and Port 80.
# PHP
Install PHP with `sudo apt install php`. Install the Apache PHP module with `sudo apt install libapache2-mod-php`. Enable the PHP module with Webmin through `Apache Webserver` -> `Global configuration` -> `Configure Apache Modules`.
# MySQL (MariaDB)
Install the MySQL database server with Webmin. Create a user with `User Permissions` and grant the user all permissions. Create a general purpose database. For example, create a database called dpba that can be used to store WordPress tables.

