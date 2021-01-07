# Systemarchitektur

## viControl: Benutzer-Schnittstelle
* Initialisiere Kommunikation
* Sende Lese-Kommando 
* Sende Schreib-Kommando

## Datenstrukturen zur Umwandlung von seriellen Daten in strukturierte Datentypen und zurück
viTelegram: Komplettes Telegram mit Header, Kommando, Daten etc.
viCommand: Bereitstellung der Viessmann-Commandos in Python
viData: Bereitstellung der Viessmann-Datentypen in Python


## viSerial: Low-Level-Funktionalität (read/write einzelner Bytes), wird von viControl aufgerufen




