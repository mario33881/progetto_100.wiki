# Raspberry Pi
![](https://i.imgur.com/7nWWplK.png) <br />
This page is an index (with small description) of the instructions to follow to prepare the raspberry to:
* install apache and set up the frontend and backend of the UI
* install mysql and import the database
* create an Access Point where the node MCUs are going to connect to
> You should follow this order

## Automatic setup
From the 01_03 commit you can execute a script to automatically install
and set up everything:
1. Install Raspbian
2. Download this repository
3. Go to the ```raspberry/auto``` folder and open the terminal
4. Set the sh files as executable with this command:
```
find . -type f -iname "*.sh" -exec chmod +x {} \;
```
5. Change these variables to your liking in the ```autoinstall.sh``` file
```
mysqlpass : password for mysql (user is root)
touchdevice : device with touch input
hostapd_ip : static ip of raspberry pi
hostapd_ssid : name of the Access Point network
hostapd_password : password to connect to the AP
```
6. Execute the file by entering this command:
```
./autoinstall.sh
```

## [Web server](https://github.com/mario33881/progetto_100/wiki/Web_server)
![](https://i.imgur.com/OUVEB8c.png) <br />
Apache is a web server that helps us host the web application on the raspberry itself.
The application is divided in two main parts:
* frontend: js is going to make requests to php to get the readings and send the settings to the database
* backend: php is going to put in and get from the database the data <br />
![](https://i.imgur.com/vleNaCl.png)

## [Database](https://github.com/mario33881/progetto_100/wiki/Database_eng)
![](https://i.imgur.com/017VPOM.jpg) <br />
To store the data read by the sensors and User settings we need a database.
The database is going to have 3 tables:
* t_sensors: the read data is going to be stored here (humidity, temperature, room, RSSI)
* t_options: it stores the settings of the user (UI color, period of time to show on the charts)
* t_colors: it stores the colors selectable by the user (hex and name of the color)

## [Network](https://github.com/mario33881/progetto_100/wiki/Network)
![](https://i.imgur.com/hAdW8KW.png) <br />
We are going to install [hostapd](https://wiki.gentoo.org/wiki/Hostapd) and setting it up to create a standalone network where the node MCUs are going to connect to
> This is going to be a brief summary of the [official guide](https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md) on the raspberrypi.org website