# Environment setup
![](https://i.imgur.com/RzJ5r4t.png)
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
11. Change the variables values to your liking and upload the sketch to the board