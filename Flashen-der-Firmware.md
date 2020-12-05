Die Firmware kann mit PlatformIO gebaut werden. Die Firmware verwendet folgende Libraries, die beim Bauen der Firmware automatisch installiert werden:
  * https://github.com/arduino-libraries/NTPClient
  * https://github.com/FastLED/FastLED
  * https://github.com/me-no-dev/ESPAsyncWebServer.git
  * https://github.com/jwrw/ESP_EEPROM.git
  * https://github.com/hideakitai/CRC.git

Das erstmalige Flashen muss über die serielle Schnittstelle (3-pin header nebem dem ESP-12F) durchgeführt werden. Nachfolgende Updates der Firmware können auch über WLAN eingespielt werden. Für das Flashen über die serielle Schnittstelle müssen in der Datei `platformio.ini` die Zeilen
```
[env:inital_upload]
upload_port = /dev/ttyUSB0
```
von den Kommentarzeichen befreit und damit aktiviert werden.
Für Linux muss `upload_port = /dev/ttyUSBx` bzw. für Windows muss `upload_port = COMx` angegeben werden.

Dann wird in PlatformIO der Task `Upload` aus der Kategorie `[env:inital_upload]` gestartet.
Sobald PlatformIO versucht zu flashen, die Taste `FLASH` drücken und gedrückt halten, `RESET` kurz drücken und dann `FLASH` loslassen. 

Danach sollte der Fortschritt des Software Downloads angezeigt werden. Wenn man später über WLAN flashen will muss man die zwei Zeilen in platformio.ini wieder mit reinnehmen und die IP Adresse der Wortuhr anpassen.

Sobald man die Spannungsversorgung ab- und wieder einschaltet läuft die Firmware hoch.