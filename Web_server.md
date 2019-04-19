# Web server
![](https://i.imgur.com/OUVEB8c.png) <br />
Apache is a web server that helps us host the web application on the raspberry itself. <br />
The application is divided in two main parts:
* frontend: js is going to make requests to php to get the readings and send the settings to the database
* backend: php is going to put in and get from the database the data <br />
![](https://i.imgur.com/vleNaCl.png)
> These instructions are taken from [this guide](https://pchelp.ricmedia.com/setup-lamp-server-raspberry-pi-3-complete-diy-guide/) 
## Preliminary phase - Update raspbian
![](https://i.imgur.com/NZ9Tl7f.png) <br />
It is important to be sure that we are using the latest updates of raspbian. To do all the updates, execute this commands on the terminal:

    sudo apt-get update
    sudo apt-get upgrade -y
    
## Install and setup Apache2
![](https://i.imgur.com/OUVEB8c.png) <br />
Install apache and enable mod_rewrite:

    sudo apt-get install apache2 -y
    sudo a2enmod rewrite
    sudo service apache2 restart

To allow .htaccess overrides in the "/var/www" directory
we need to open the "/etc/apache2/apache2.conf" file:

    sudo nano /etc/apache2/apache2.conf

And change "AllowOverride None" to "AllowOverride All":
    
    <Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

Restart Apache2:

    sudo service apache2 restart

If you open a browser and type on the url bar the raspberry ip address
(or "localhost" if you are using a browser on the raspberry itself)
you should see the default apache2 page.
## Install and setup PHP
![](https://i.imgur.com/vleNaCl.png) <br />
Install PHP by executing the following command:

    sudo apt-get install php libapache2-mod-php -y
    
Test if php is working by creating a php file:
    
    cd /var/www/html
    sudo nano index.php

entering the following code into the new file:
```php
<?php echo "Hello World"; ?>
```
hold <kbd>CTRL</kbd> + <kbd>O</kbd> to save, then <kbd>CTRL</kbd> + <kbd>X</kbd> to exit nano, go back on your browser and refresh the page by hitting <kbd>CTRL</kbd> + <kbd>F5</kbd>.

If you see a blank webpage with the text "Hello World" everything works!

## Set up the monitoring system
Place the content of the folder:

    https://github.com/mario33881/progetto_100/tree/master/raspberry/var/www

Inside the folder:

    /var/www

You are going to change the credentials to match yours in the "Database" page

## More informations about the system
When the pages are ready, Check out these wiki pages:
* backend
* frontend