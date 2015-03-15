#Prototyp 2
Beim Prototyp 2 geht es vor allem um die Umstellung von Arduino-Board nach ATtiny85-Chip.

##Aufbau
Hier der Schematische Aufbau:

![Schaltplan](https://github.com/chkummer/WasserSteuerung/blob/master/hardware/WasserSensor_Prototyp2_Schaltplan.png)

...hier der Aufbau auf der Steckplatine: 

![Steckplatine](https://github.com/chkummer/WasserSteuerung/blob/master/hardware/WasserSensor_Prototyp2_Steckplatine.png)

##Programierung
Um den ATtiny zu Programmieren 
kann man nach den folgenden 'High-Low Tech' Anleitungen verfahren: [Programming an ATtiny w/ 
Arduino](http://highlowtech.org/?p=1695) resp. [Arduino board as ATtiny programmer](http://highlowtech.org/?p=1706). Dazu muss die Arduino IDE mit der [ATtiny Unterstuetzung](https://github.com/damellis/attiny) ausgestattet werden. Leider hatte ich Probleme mit der Seriellen-Kommunikation. Musste dann die boards.txt Datei etwas anpassen (bootloader fuse low=0xe2, high=0xdc, ext=0xff). Dabei half die [Engbedded AVR Fuse Calculator](http://www.engbedded.com/fusecalc) Webseite. 
![Programierung](https://cloud.githubusercontent.com/assets/152939/6656803/74f589ec-cb36-11e4-8ee1-1a6353d2e82d.jpg)

Testen der Sensor Werte via FTDI/USB-Kabel und Terminal:
![Testen Sensor Werte](https://cloud.githubusercontent.com/assets/152939/6098313/c71f4b44-afda-11e4-99cd-9fb1ea4fc8fb.jpg)

![Gesammtaufbau des Tests mit Wasser](https://cloud.githubusercontent.com/assets/152939/6098309/c67fbe8a-afda-11e4-9a36-cc7c6ad78c93.jpg)

![Wasser Aufbau des Tests mit Wasser](https://cloud.githubusercontent.com/assets/152939/6098310/c6804b2a-afda-11e4-8cf8-665a2a80e8a6.jpg)

![Elektronik Aufbau des Tests mit Wasser](https://cloud.githubusercontent.com/assets/152939/6098315/c7201394-afda-11e4-87d3-e6c8462a0abb.jpg)