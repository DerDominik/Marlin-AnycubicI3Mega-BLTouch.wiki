# Aufbauplan BLTouch

### Was wird benötigt?
- BLTouch
- BLTouch Mount - [Link](https://github.com/MarlinFirmware/Marlin)
- Leitungen zum verdrahten (Servo-Verlängerungen fand ich praktisch)

### BLTouch Mount
Aufgrund der Wärme im Druckkopf sollte der Halter die Wärme auch aushalten können. Ich habe meinen Halter mit ABS drucken lassen, PETG soll angeblich aber auch funktionieren.

### Montage
Der Halter kann man direkt mit mit der oberen Abdeckung des Druckkopfs verschrauben. Zu beachten ist, dass der Halter so weit wie möglich vom Hotend entfernt angebracht und verschraubt wird<br>
![](https://github.com/DerDominik/Marlin-AnycubicI3Mega-BLTouch/raw/master/wiki/00_BLTouch_Halter.jpg)<br>
Damit der BLTouch korrekt funktionieren kann, müsst ihr auch den Weg des BLTouch Pins prüfen. Im ausgefahrenen Zustand muss der Pin tiefer als die Nozzle sein, im eingefahrenen Zustand muss der Pin überhalb der Nozzle sein. Ihr müsst daher unter Umständen die Höhe des Halters mit Unterlegscheiben anpassen<br>
![](https://github.com/DerDominik/Marlin-AnycubicI3Mega-BLTouch/raw/master/wiki/00_BLTouch_Halter02.jpg)

### Verdrahten
Hier gibt es zwei Möglichkeiten, bei der ich näher auf die von mir genutzte Möglichkeit eingehen werde. Die andere Möglichkeit werde ich hinterher nur exemplarisch darstellen, sollte aber genauso funktionieren.
Die erste Methode hat den Vorteil, dass man zwei Leitungen des BLTouch direkt an die Hotend-Platine anlöten kann, da diese über die bestehende Leitungskette schon mit dem Mainboard verbunden sind. Allerdings ist das anlöten etwas fricklig, weswegen sich für Ungeübte unter Umständen die zweite Methode anbietet.

#### Methode 1
- Abdeckung des Druckkopfs sowie die Interface-Platine demontieren und die beiden Pins wie im Bild anlöten (es handelt sich um die beiden äußeren Pins auf der rechten Seite der unteren Leiste)<br>
![](https://github.com/DerDominik/Marlin-AnycubicI3Mega-BLTouch/raw/master/wiki/01_BLTouch_Hotend.jpg)
- Vom BLTouch Signal und Ground (Schwarz und Weiß) mit einem 2-poligen Dupont Stecker konfektionieren. Vorteil ist, dass man bei Bedarf die Verbindung trennen kann
- Die anderen 3 Signale auch mit einem 3-poligen Dupont Stecker konfektionieren und die Leitungslänge nur so lang wählen, dass dieser aus dem Druckkopf rauskommt<br>
![](https://github.com/DerDominik/Marlin-AnycubicI3Mega-BLTouch/raw/master/wiki/03_BLTouch_Druckkopf.jpg)<br>
![](https://github.com/DerDominik/Marlin-AnycubicI3Mega-BLTouch/raw/master/wiki/04_BLTouch_Druckkopf.jpg)
- Mit 2-3 Servo Verlängerungen die Leitungen parallel zur restlichen Leitungskette verlegen, so dass man am Ende kurz vor dem Verbinder in den Anycubic ankommt<br>
![](https://github.com/DerDominik/Marlin-AnycubicI3Mega-BLTouch/raw/master/wiki/05_BLTouch_Verbinder.jpg)
- Von den markierten Kontakten (Stiftleiste ist markiert und auch schon verlötet) eine Leitung nach außen legen, die man dann mit der "von oben" kommenden Leitung verbinden kann<br>
![](https://github.com/DerDominik/Marlin-AnycubicI3Mega-BLTouch/raw/master/wiki/02_BLTouch_Trigorilla.jpg)
- Selbst habe ich das untere Gehäuseblech des Anycubic weggelassen, daher konnte ich die Leitung ohne Probleme nach außen legen. Durch die Lüftungsschlitze sollte es jedoch auch kein Problem sein
- Fertig! :-)

#### Methode 2
Hierbei werden alle 5 Leitungen vom BLTouch in den Anycubic gezogen. Die beiden Signale, die vorher an die Hotend Platine angelötet wurden, können hierbei am Mainboard angelötet werden. Die Lötpunkte sind hierbei etwas größer, was den Anschluss unter Umständen einfacher machen kann<br>
![](https://github.com/DerDominik/Marlin-AnycubicI3Mega-BLTouch/raw/master/wiki/06_BLTouch_Alternative.jpg)

### Quelle
BLTouch Mount - https://www.thingiverse.com/thing:2824005<br>
BLTouch Verdrahtung - https://www.thingiverse.com/groups/anycubic-i3-mega/forums/general/topic:29250 bzw. https://www.thingiverse.com/asset:77951