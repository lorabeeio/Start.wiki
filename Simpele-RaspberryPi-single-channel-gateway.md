# LoRaWan Single Channel Gateway Raspberry Pi met HopeRFM95

Met dank aan M. Rudolph 

##inleiding
Met de Single channel gateway is mogelijk om packets van nodes,  te forwarden naar de backend (bijv: The Things Network ofwel TTN).  Het is geen volwaardige gateway maar geschikt voor het testen. Check http://thethingsnetwork.org/api/v0/nodes/02013B01/ voor een van mijn nodes via de single channel gateway.

## Hardware:
1.	Raspberry Pi:
1.	€ 27,95 B+:  https://www.sossolutions.nl/raspberry-pi-model-b-plus
2.	€ 8.95 2A voeding https://www.sossolutions.nl/2a-via-stopcontact
2.	LoRa module:
1.	€ 10,98 HopeRFM95: http://www.hoperf.nl/RFM95W
2.	€ 7,42 Adapt_RFM95W: http://www.hoperf.nl/RFM95W
3.	€5,39 868 Mhz antenne SMA: http://www.hoperf.nl/Webwinkel-Product-24476807/868-MHz-antenne-SMA-knik.html
4.	Totaal incl btw +/- € 70,-

Aansluiten hardware:
voor de pinning van de pi zie: https://www.raspberrypi.org/documentation/usage/gpio-plus-and-raspi2/
voor de benodigde pinning van de RFM95W: 

RFM95W - Raspberry PI
3.3V - 3.3V (header pin #1) 
GND - GND (pin #6) 
MISO - MISO (pin #21) 
MOSI - MOSI (pin #19) 
SCK - CLK (pin #23) 
NSS - GPIO6 (pin #22) 
DIO0 - GPIO7 (pin #7) 
RST - GPIO0 (pin #11)

## Installatie en configuratie Raspbian
* Download en unzip https://downloads.raspberrypi.org/raspbian_lite_latest 
* Installeer het imageop de sd card (zie https://www.raspberrypi.org/documentation/installation/installing-images/)
* Indien ingelogd, start  raspi-config. zie:  
  * https://www.raspberrypi.org/documentation/configuration/raspi-config.md 
  * https://www.raspberrypi.org/documentation/linux/usage/users.md

## Netwerkconfiguratie (alleen nodig met wifi dongle, kabel werkt al):
* Indien niet ingelogd  Start Putty en inloggen als “pi”, standaard wachtwoord: raspberry
* Aanpassen wpa_supplicant.conf voor eventueel remote wireless configiguratie 
* Sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
`ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev`
	`update_config=1`
	
	`network={`
	        `ssid="”`
	`"       psk="”`
	`}`
* 	Save:  Ctrl-X
*	Y
*	Enter

	
## Laatste upsdates ophalen:
* sudo apt-get update
* sudo apt-get upgrade

## git en wiringpi installeren installeren
* sudo apt-get install git wiringpi

## Installatie configuratie Single_Channel Packet Forwarder
Source: https://github.com/tftelkamp/single_chan_pkt_fwd
1.	Inloggen op RPi,
1.	Mkdir github 
2.	cd github
3.	git clone https://github.com/tftelkamp/single_chan_pkt_fwd
4.	sudo nano main.cpp
1.	static const int CHANNEL = 0;
2.	// Set spreading factor (SF7 - SF12)
3.	sf_t sf = SF7;
4.	// Set center frequency
5.	uint32_t  freq = 868100000; // in Mhz! (868.1)

6.	// Set location
7.	float lat=51.42238;  //gebruik je eigen locatie gegevens
8.	float lon=5.50095;  //gebruik je eigen locatie gegevens
9.	int   alt=8;              // 
10.	
11.	/* Informal status fields */
12.	static char platform[24]    = "Single Channel Gateway";  /* platform definition */
13.	static char email[40]       = "Beschrijving  gateway";                        /* used for contact email */
14.	static char description[64] = ""; /* used for free form description */
15.	
16.	// define servers
17.	// TODO: use host names and dns
18.	#define SERVER1 "54.72.145.119"    // The Things Network: croft.thethings.girovito.nl 
19.	//#define SERVER2 "192.168.1.44"      // local
Save:  Ctrl-X
Y
Enter

##Compile:
20.	Make
5.	Volg de rest van de aanwijzingen op  https://github.com/tftelkamp/single_chan_pkt_fwd
1.	Installatie wiringpi en de GPIO verbindingen van RPI en HopeRF

Tools
Nog niet getest!!
lorawan-parser:
1.	source: https://github.com/JiapengLi/lorawan-parser
2.	commando: git clone https://github.com/JiapengLi/lorawan-parser
3.	cd lorawan-parser
4.	autoreconf -i
5.	./configure
6.	Make
Refer to util/test/main.c to know the usage of lorawan API
After compile find lwp.exe/lwp under util/parser/ directory to parse the LoRaWAN frame.
Start:
1.	./lwp -c lwp-config.json






