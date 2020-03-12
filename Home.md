# Single Chanel LoRa Gateway: Heltec esp32

De code is een aangepaste fork van https://github.com/things4u/ESP-1ch-Gateway

De aanpassingen zitten met name in `platformio.ini`, waar alle instellingen via defines gezet worden, specifiek voor de Heltec en de EHCNB instellingen.

Na flashen van de Heltec krijg je een nieuw wifi netwerk: *EHCNB_Heltec_GW*. Het wachtwoord staat in de `platform.ini` file. 

Na verbinden met dit netwerk kun je de esp laten verbinden met je eigen netwerk. 

Als dat klaar is, dan krijg je een ip adres binnen je eigen netwerk te zien op het OLED scherm van de Heltec. 

Hier kun je met je browser heen surfen. Op de pagina die je daar te zien krijg, zie je het *Gateway ID* staan. Dit ID heb je nodig bij the things network. Maak [een nieuwe gateway aan](https://console.thethingsnetwork.org/gateways/register) en vink "I'm using the legacy packet forwarder" aan. Bij *Gateway EUI* kun je dan je op de gateway gevonden *Gateway ID* invullen. 

Vul ook de rest in en registreer de gateway. C'est tout!

## Driver 

Wanneer de Heltec niet wil uploaden, check dan of je de driver wel hebt geïnstalleerd:
https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers

