# Configurazione ambiente
![](https://i.imgur.com/RzJ5r4t.png)
1. Scarica l' Arduino IDE (> 1.8.7 ) [Here](https://www.arduino.cc/en/Main/Software)
2. Installa i driver USB , scaricali [Qui](https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx)
3. Aggiungi questa riga in  “Url aggiuntive per il gestore di schede” in ```File -> Impostazioni```
```
http://arduino.esp8266.com/stable/package_esp8266com_index.json
```
4. Riavvia Arduino IDE
5. Vai in ```Strumenti -> Scheda -> Gestore Schede``` e installa il pacchetto ```esp8266``` by ESP8266 Community
6. Riavvia l' Arduino IDE
7. Cambia la scheda corrente in ```Generic ESP8266 Module``` dal menu strumenti
8. In strumenti, assicurati di selezionare queste impostazioni:
* Flash Mode = QIO
* Flash Frequency = 40MHz
* CPU Frequency = 80MHz
* Flash Size = 4M 1M SPIFFS
* Reset Method = nodemcu
* Upload Speed = 115200
9. Scarica queste librarie da ```Sketch -> #Include Libraria -> Gestore librerie```
* Adafruit Unified Sensor by Adafruit
* DHT Sensor Library by Adafruit
10. Seleziona la porta corretta nel menu Strumenti
11. Cambia le variabili come preferisci e carica lo sketch nella scheda