# LoRaWan Single Channel Gateway Raspberry Pi met HopeRFM95

Met dank aan M. Rudolph 

##inleiding
Met de Single channel gateway is mogelijk om packets van nodes,  te forwarden naar de backend (bijv: The Things Network ofwel TTN).  Het is geen volwaardige gateway maar geschikt voor het testen. Check http://thethingsnetwork.org/api/v0/nodes/02013B01/ voor een van mijn nodes via de single channel gateway.

## Hardware:
|Item | Prijs | Link |
|---|---:|---|
|Raspberry Pi B+: | € 27,95 | https://www.sossolutions.nl/raspberry-pi-model-b-plus |
| 2A voeding |  € 8.95 | https://www.sossolutions.nl/2a-via-stopcontact |
|HopeRFM95 | € 10,98 | http://www.hoperf.nl/RFM95W |
|Adapt_RFM95W | € 7,42 |  http://www.hoperf.nl/RFM95W
|868 Mhz antenne SMA | €5,39 | http://www.hoperf.nl/Webwinkel-Product-24476807/868-MHz-antenne-SMA-knik.html |
|	Totaal incl btw | +/- € 70 |

Aansluiten hardware:
--------------------
voor de pinning van de pi zie: https://www.raspberrypi.org/documentation/usage/gpio-plus-and-raspi2/

voor de benodigde pinning van de RFM95W: 

| RFM95W | Raspberry PI Signal | Header PIN# |
|---|---|---|
|3.3V | 3.3V  | #1  |
|GND  | GND   | #6  | 
|MISO | MISO  | #21 | 
|MOSI | MOSI  | #19 | 
|SCK  | CLK   | #23 | 
|NSS  | GPIO6 | #22 | 
|DIO0 | GPIO7 | #7  |
|RST  | GPIO0 | #11 |

## Installatie en configuratie Raspbian
* Download en unzip https://downloads.raspberrypi.org/raspbian_lite_latest 
* Installeer het image op de sd card (zie https://www.raspberrypi.org/documentation/installation/installing-images/)
* Indien ingelogd, start  raspi-config. zie:  
  * https://www.raspberrypi.org/documentation/configuration/raspi-config.md 
  * https://www.raspberrypi.org/documentation/linux/usage/users.md

## Netwerkconfiguratie (alleen nodig met wifi dongle, kabel werkt al):
* Indien niet ingelogd  Start Putty en inloggen als “pi”, standaard wachtwoord: raspberry
* Aanpassen wpa_supplicant.conf voor eventueel remote wireless configiguratie 

```Sudo nano /etc/wpa_supplicant/wpa_supplicant.conf```

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
	update_config=1
	
	network={
	        ssid="”
	        psk="”
	}
```
Save:  `<Ctrl-X>` `<Y>` en `<Enter>`

	
## Laatste upsdates ophalen:
```
sudo apt-get update
sudo apt-get upgrade
```

## git en wiringpi installeren installeren
```sudo apt-get install git wiringpi```

## Installatie configuratie Single_Channel Packet Forwarder
Source: https://github.com/tftelkamp/single_chan_pkt_fwd

1.	Inloggen op RPi,
```
mkdir github 
cd github
git clone https://github.com/tftelkamp/single_chan_pkt_fwd
```

Now edit the `main.cpp` file:
```
sudo nano main.cpp
```
And and change the configuration to the following:
```
static const int CHANNEL = 0;
// Set spreading factor (SF7 - SF12)
sf_t sf = SF7;
// Set center frequency
uint32_t  freq = 868100000; // in Mhz! (868.1)

// Set location
float lat=51.42238;  //gebruik je eigen locatie gegevens
float lon=5.50095;  //gebruik je eigen locatie gegevens
int   alt=8;              // 

/* Informal status fields */
static char platform[24]    = "Single Channel Gateway";  /* platform definition */
static char email[40]       = "Beschrijving  gateway";                        /* used for contact email */
static char description[64] = ""; /* used for free form description */
	
// define servers
// TODO: use host names and dns
#define SERVER1 "54.72.145.119"    // The Things Network: croft.thethings.girovito.nl 
//#define SERVER2 "192.168.1.44"      // local
```
Save:  `<Ctrl-X>` `<Y>` `<Enter>`

##Compile:
``` make ```

5.	Volg de rest van de aanwijzingen op  https://github.com/tftelkamp/single_chan_pkt_fwd
1.	Installatie wiringpi en de GPIO verbindingen van RPI en HopeRF

Tools
Nog niet getest!!
lorawan-parser:
1.	source: https://github.com/JiapengLi/lorawan-parser

2.	commando: 
```
git clone https://github.com/JiapengLi/lorawan-parser
cd lorawan-parser
autoreconf -i
./configure
make
```

Refer to util/test/main.c to know the usage of lorawan API
After compile find `lwp.exe/lwp` under `util/parser/` directory to parse the LoRaWAN frame.
Start:

```
./lwp -c lwp-config.json
```





