# NODEMCU_SKETCH

## Introduction

This sketch connects to the Raspberry pi's Access Point,
reads humidity and temperature with a DHT22 sensor
and does a GET request to send the read data

## Usage

Prepare the Arduino environment for the sketch upload:
1. Download Arduino IDE (> 1.8.7 ) [Here](https://www.arduino.cc/en/Main/Software)
2. Install USB drivers, download [Here](https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx)
3. Add this to the “Additional Boards Manager URLs” in the Arduino IDE
```
http://arduino.esp8266.com/stable/package_esp8266com_index.json
```
4. Restart the Arduino IDE
5. Go to ```Tools -> Board -> Boards Manager``` and install the ```esp8266``` package by ESP8266 Community
6. Restart the Arduino IDE
7. Change the current board to ```Generic ESP8266 Module``` under the tools menu
8. Under tools, make sure this settings are selected:
* Flash Mode = QIO
* Flash Frequency = 40MHz
* CPU Frequency = 80MHz
* Flash Size = 4M 1M SPIFFS
* Reset Method = nodemcu
* Upload Speed = 115200
9. Download these libraries from ```Sketch -> Include Library -> Libraries Manager```
* Adafruit Unified Sensor by Adafruit
* DHT Sensor Library by Adafruit
10. Select the correct port under the Tools menu

Change the variables values: 

For production:
* dhtConnected has to be set to True to use the DHT sensor
* serialDebug should be set to False, the serial monitor won't show anything

Customizable variables:
every variable but the timeSinceLastRead variable can be customized
> Changing certain variables obligates you to change other configurations
> accordingly. For example change the WIFI_SSID to be equal to the raspberry pi's AP SSID

Upload the sketch:
upload the sketch to the board using the upload button

## Description 

1. The script includes the necessary libraries to connect to the wifi,
make the GET request and read data from the DHT sensor

2. Defines global variables and objects:
	
	Debug / Dev Variables:
	* dhtConnected : if True read data from the sensor, else use static data 
	(humidity, celsiusTemp and heatIndexCelsius default values)
	* serialDebug : if True the serial monitor is used to print important informations for debug porpuse
	
	Network variables:
	* node : host number of the nodemcu of the IP address
	* group : last number of the network IP address
	* s_node : string that identifies the nodemcu and its location
	* php_file : string with the URL to the php file that handles the GET request
	* WIFI_SSID : raspberry pi's access point SSID
	* WIFI_PASS : raspberry pi's access point password
	* ip : object with the nodemcu's IP ( 192.168.<group>.<node> )
	* gateway : object with the raspberry pi's IP ( 192.168.<group>.1 )
	* subnet : object with the network's subnet mask ( 255.255.255.0 )
	* http : object, http client used to make the GET request
	
	DHT sensor variables:
	* DHTPIN : DHT's data pin to read
	* DHTTYPE : DHT's type (DHT22)
	* timeSinceLastRead : integer that contains how much time passed since last sensor reading 
	(should be defined as zero)
	* timeToWait : integer, it's the time to wait between each reading 
	(its minimum value has to be 2000 [ms], lower values will be set to 2000 in the setup() function)
	* dht : object used to read humidity and temperature, it uses DHTPIN and DHTTYPE

3. The setup() function gets called:

		setup()
	The function first calls the WLANconnessione() function 
    to connect the nodemcu to the raspberry pi's access point
	and then it makes sure that the time to wait between each reading is at least 2 seconds long
	(timeToWait is minimum 2000 [ms])
	
	If serialDebug is True, the serial communication is initialized 
	and its timeout gets set and waits that the initialization is completed

4. The WLANconnessione() function gets called:

		WLANconnessione()
	This function connects the nodeMCU to the WiFi AP
   
    It disables and then re-enables the WiFi Station Mode to be sure that the nodeMCU 
	doesn't try to connect to the AP while its already connected,
	
	It sets ip, gateway and subnet mask and uses ssid and password 
	to try to connect to the AP. 
	If 15 seconds pass without a successfull connection the function ends

5. The loop() function keeps getting called until the device is on

		loop()
	
	The function checks that the nodeMCU is connected, if it's not then the WLANconnessione() function
	gets called.
	
	It then gets the RSSI of the network
	
	If dhtConnected is true:
     
    * every two seconds at least ( <timeToWait> ) it reads the data from the sensor, 
    check that the reading has been successfull and calculates the heat index, 
    the temperature felt by humans that also takes humidity in count
    
    else fake data is used for testing purposes.
    
    This data (fake or read from the sensor) and the RSSI are used by the reportData() function
	
	> timeSinceLastRead takes count of the time is passed from the last reading

6. The reportData() function gets called:

		reportData(float humidity, float celsiusTemp, float heatIndexCelsius, int t_rssi)
	
	This function takes its parameters:
    * humidity = float, humidity percentage
    * celsiusTemp = float, temperature ( measured in Celsius )
    * heatIndexCelsius = float, heat index ( measured in Celsius )
    * t_rssi = RSSI (Received Signal Strenght Indicator) of the network
   
    and it converts them into strings so that they
	can be combined has a URL for the GET request

## Requirements
* Arduino IDE configured to upload ESP8266 sketches