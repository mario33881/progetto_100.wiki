# Raspberry Pi
![](https://i.imgur.com/7nWWplK.png) <br />
Questa pagina e' un indice (con breve descrizione) delle istruzioni da seguire per preparare il raspberry a:
* Server web: installare apache e preparare frontend e backend dell'interfaccia utente
* Database: installare mysql e importare il database
* Rete: creare un Access Point a cui si collegheranno i node MCU
> Dovresti seguire questo ordine

## Installazione automatica
Dalla versione 01_03 e' possibile eseguire uno script per automatizzare
il processo di configurazione e installazione:

1. Installa Raspbian
2. Scarica i file dal repository
3. Vai nella cartella ```raspberry/auto``` e apri il terminale
4. Imposta gli script sh come eseguibili con il comando:
```
find . -type f -iname "*.sh" -exec chmod +x {} \;
```
5. Cambia queste variabili come preferisci nel file ```autoinstall.sh```:
```
mysqlpass : password per mysql (l'utente e' root)
touchdevice : dispositivo con input touch
hostapd_ip : IP statico del raspberry pi
hostapd_ssid : nome della rete dell' Access Point
hostapd_password : password per connettersi all'AP
```
6. Esegui lo script digitando questo comando:
```
./autoinstall.sh
```

## [Server web](https://github.com/mario33881/progetto_100/wiki/Server_web)
![](https://i.imgur.com/OUVEB8c.png) <br />
Apache e' un server web che ci aiuta a "hostare" l'applicazione web sul raspberry.
L'applicazione e' divisa in due parti principale:
* frontend: js fara' richieste a php per ottenere le rilevazioni e mandere le impostazioni al database
* backend: php mettera' e recuperera' i dati dal database <br />
![](https://i.imgur.com/vleNaCl.png)

## [Database](https://github.com/mario33881/progetto_100/wiki/Database_ita)
![](https://i.imgur.com/017VPOM.jpg) <br />
Per salvare i dati rilevati dai sensori e le impostazioni utente abbiamo bisogno di un database.
Il database avra' 3 tabelle:
* t_sensors: i dati rilevati fineranno qui (umidita', temperatura, stanza, RSSI)
* t_options: memorizza le impostazioni dell'utente (colore dell'interfaccia, periodo di tempo da visualizzare nei grafici)
* t_colors: contiene i colori selezionabili dall'utente (esadecimale e il nome del colore)

## [Rete](https://github.com/mario33881/progetto_100/wiki/Rete)
![](https://i.imgur.com/hAdW8KW.png) <br />
Installeremo [hostapd](https://wiki.gentoo.org/wiki/Hostapd) e lo configureremo per creare una rete standalone a cui si collegheranno i node MCU
> Questa parte sara' un breve riassunto della [guida ufficiale](https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md) sul sito raspberrypi.org