# Database
![](https://i.imgur.com/017VPOM.jpg) <br />
To store the data read by the sensors and User settings we need a database.
The database is going to have 3 tables:
* t_sensors: the read data is going to be stored here (humidity, temperature, room, RSSI)
* t_options: it stores the settings of the user (UI color, period of time to show on the charts)
* t_colors: it stores the colors selectable by the user (hex and name of the color)

## Preliminary phase - Update raspbian
![](https://i.imgur.com/NZ9Tl7f.png) <br />
It is important to be sure that we are using the latest updates of raspbian. To do all the updates, execute this commands on the terminal:

    sudo apt-get update
    sudo apt-get upgrade -y

## Install Mysql
> Before installing Mysql, install apache2 and php

Install Mysql:
    
    sudo apt-get install mysql-server php-mysql -y
    sudo service apache2 restart

## Import database
Import .sql file using this command

    sudo mysql < progetto_100-master/raspberry/db100_100.sql

> Note change "progetto_100-master/raspberry/db100_100.sql" depending on your current directory on the terminal

# Change Mysql password
By default mysql is accessible only via terminal using sudo like this:

    sudo mysql

But we want to access to the database using username and password with php.
To do that start mysql shell using the command above and change the password of root user:

    GRANT ALL PRIVILEGES on *.* to 'root'@'localhost' IDENTIFIED BY '<pass>';

> Replace <pass> with the new password

Now flush the privileges with:

    FLUSH PRIVILEGES;

# Change credentials file
Now you can open the credentials file

    sudo nano /var/www/credentials/credentials.ini

and put in the new credentials:

    DB_USER100=yourusername
    DB_PASS100=yourpassword

> Replace "yourusername" with "root" and "yourpassword" with the new password