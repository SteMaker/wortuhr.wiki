Wenn die Uhr keine WLAN-Konfiguration hat, erstellt sie automatisch den WLAN Accesspoint `WORTUHR_AP` und zeigt das Wort `WLAN` in blauer Farbe an.

Mit einem PC oder Smartphone muss man sich mit diesem WLAN Accesspoint verbinden. In einem Webbrowser wird die IP-Adresse `192.168.25.1` eingegeben und über das Webinterface die SSID und das WLAN-Passwort seines eigenen WLANs eingeben. 

Achtung, die Seite ist nur über `http://192.168.25.1` aufrufbar und nicht über `https`.

Nach dem Speichern dieser Einstellungen startet die Wortuhr neu und sollte sich automatisch mit dem eigenen WLAN verbinden. Kurze Zeit später erscheint die aktuelle Uhrzeit.

Der Accesspoint wird nach 15 Minuten automatisch abgeschaltet, egal ob sich jemand verbunden hat oder nicht. Um ihn wieder zu aktivieren, muss die Uhr neu gestartet werden.


Um die Konfiguration zu ändern, wird kurz der Taster `CONFIG` gedrückt. Dabei werden sofort alle Einstellungen gelöscht, die Wortuhr startet neu und erstellt wieder den WLAN Accesspoint `WORTUHR_AP`.