Die Angaben *links* und *rechts* beziehen sich auf die Draufsicht auf die LEDs, genau so wie sie nachher auch von der Vorderseite der Wortuhr gesehen werden.

Zuerst muss der WS2812B-LED-Streifen in 11 Stücke mit je 11 LEDs geschnitten werden. 

Diese werden dann in wechselnder Orientierung aufgeklebt (`Din` und `DO` und die kleinen Pfeile beachten), dass der oberste Streifen von rechts nach links führt.

![Rückseite mit LED-Streifen](https://github.com/SteMaker/wortuhr/blob/master/pics/rueckseite_bestueckt_richtung.jpg)

Anschließend werden die LED-Streifen in Schlangenlinien mit Litze verbunden.
Der `Din` oben rechts wird an der Steuerplatine an **LED DATA** angeschlossen.

Jeder Streifen muss mit `+5V` und `GND` verbunden werden. Zur besseren Kabelführung an der Platine empfiehlt es sich, `GND` von links und `+5V` von rechts anzuschließen.

![Rückseite mit LED-Streifen und Litzen](https://github.com/SteMaker/wortuhr/blob/master/pics/rueckseite_bedrahtet.jpg)
