#WasserSteuerungWiki Hauptseite
Mittels eines Sensors ein Magnetventils den Wasserfluss steuern (Kanister voll = stop). Wenn man einen Umkehr-Osmose Wasserfilter (wie z.B. [Nimbus CD-6](http://www.gesundes-wasser.ch)) kann dies schnell mal mehrere Stunden dauern (meistens vergisst man es und stellt zu spät das Wasser wieder ab).

##Die Idee
Diese Applikation soll mittels eines Sensors erkennen ob der Kanister bereist voll ist und 
entsprechend das Magnetventil schliessen. Das Magnetventil habe ich bei Play-Zone.ch ([ROB-10456](http://www.play-zone.ch/de/magnetventil-solenoid-valve-12v-3-4.html)). 
Es ist im Normalzustand geschlossen, es oeffnet sich sobald am Magnetventil eine Spannung 
von 12VDC (170mA) zugeführt wird. Die Grundidee stammt vom H2OhNo-Projekt von SparkFun ([Produkt-Seite](https://www.sparkfun.com/products/12069) / [Projekt-Seite](https://github.com/sparkfun/H2OhNo)).  
Der Sensor besteht lediglich aus zwei Drähten (eine Masse und der zweite am Analog/Digital-Wander angeschlossen). Für die Entwicklung (Prototyp) habe ich ein Arduino Duemilanove verwendet. Im Produkt soll ein ATtiny85 (oder ATtiny45 je nach Verfügbarkeit) zum Einsatz kommen. Um den ATtiny zu Programmieren 
kann man nach den folgenden 'High-Low Tech' Anleitungen verfahren: [Programming an ATtiny w/ 
Arduino](http://highlowtech.org/?p=1695) resp. [Arduino board as ATtiny programmer](http://highlowtech.org/?p=1706). Dazu muss die Arduino IDE mit der [ATtiny Unterstuetzung](https://github.com/damellis/attiny) ausgestattet werden. 

##Verwendete Werkzeuge
###Hardware
- [Arduino Duemilanove](http://arduino.cc/en/pmwiki.php?n=Main/arduinoBoardDuemilanove)
- [Protoshield V5 für Arduino - Kit](http://www.play-zone.ch/de/protoshield-v5-fur-arduino-kit.html)
- [USB/FTDI-Cable](https://www.sparkfun.com/products/9718) (Computer-Konsole)
- [RedPark RJ45-Cable with DB9 Adapters](https://www.redpark.eu/iOSWeb/en/1411.php) + [P4 RS232 to TTL Serial Adapter Kit](http://moderndevice.com/product/p4-rs232-to-ttl-serial-adapter-kit/) (iOS-Konsole)

###Software
- [Arduino IDE Version 1.0.4](http://arduino.cc/)
- [Fritzing Version 0.9.1](http://fritzing.org/)
- [CoolTerm](http://freeware.the-meiers.org/) (Computer-Konsole) 
- [Get Console](http://www.get-console.com/features/) (iOS-Konsole)

##Der Ablauf
###Vorarbeiten
Bei den Vorarbeiten ging es die mechanischen Probleme zu lösen und das Magnetventil zu testen. [[Details und Fotos zu den Vorarbeiten|Vorarbeiten]]

###Prototyp 1
Beim Prototyp 1 ging es vor allem um ein 'Gefühl' für die Werte welche als dem Analog-/Digital-Wandler 'purzeln' wenn man den 'Sensor' in der Luft respektive ins Wasser hält. [[Details und Fotos zum Prototyp 1|Prototyp 1]]

###Prototyp 2
Beim Prototyp 2 wollte ich vor allem mal auf den ATtiny85 wechseln, die Elektronik drum herum (12V nach 5V Wandler und die Ventil-Ansteuerung) Bauen und Testen. [[Details und Fotos zum Prototyp 2|Prototyp 2]]

###Prototyp 3
Nun soll das ganze auf einer Lochrasterplatine aufgebaut werden. [[Details und Fotos zum Prototyp 3|Prototyp 3]]
