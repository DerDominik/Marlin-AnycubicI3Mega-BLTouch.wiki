
# Konfiguration BLTouch

### Was wird benötigt?
- Fertig verdrahteten BLTouch
- Grundkenntnisse in Marlin-Konfiguration
- Grundkenntnnise im Kompilieren der Marlin-Firmware
- Ausdauer, bis die Konfiguration funktioniert ;-)

### Marlin-Konfiguration
Wie in der zugehörigen Readme von mir schon beschrieben, werden für den BLTouch tiefergehende Konfigurationen benötigt, weswegen ich keine vorkompilierten Hex-Files zur Verfügung stelle.
Die Konfiguration in diesem Github-Repo ist auf meinen Anycubic bezogen, welche aber vermutlich auch zum grössten Teil bei allen anderen funktionieren sollten (Achtung: Bei meinem Anycubic sind TMC2208 verbaut).

Bevor es an die Einstellung des BLTouch geht, kontrolliert bitte folgende Stellen in der Datei Configuration.h:

- Zeile 383-385 -> PID Tuning Nozzle
- Zeile 440-442 -> PID Tuning Heatbed
- Zeile 888-889 -> Maximaler Verfahrweg ab Position 0 (X ist etwas mehr, da ich die Funktion Clean Nozzle nutze)
- Zeile 892-894 -> Offset des Endstops zur Position 0

Passt bei Bedarf die Einstellungen an, kompiliert die Firmware mit diesen Änderungen und prüft dann das Verhalten eures Druckers.
Sollte alles korrekt sein, dann geht es weiter mit den BLTouch-spezifischen Einstellungen.

### BLTouch-Konfiguration
Folgende Zeilen in der Datei Configuration.h sind zum Einstellen des BLTouch noch notwendig, bzw. müssen auf die eigenen Bedürfnisse angepasst werden:

- Zeile 785 -> Abstand BLTouch zur Nozzle auf der X-Achse (ist der BLTouch links von der Nozzle montiert, hier einen negativen Wert eintragen; ansonsten einen positivieren Wert)
- Zeile 786 -> Abstand BLTouch zur Nozzle auf der Y-Achse (da beim Stock Druckkopf der BLTouch Halter nicht anders montiert werden kann, ist hier ein negativer Wert einzutragen)
- Zeile 787 -> Abstand BLTouch zur Nozzle auf der Z-Achse (anfangs erstmal auf 0 einstellen; Einstellung wird hinterher vorgenommen)
- Zeile 982-986 -> Hier könnt ihr das BLTouch Messverfahren auswählen. Ich habe mich für AUTO_BED_LEVELING_BILINEAR entschieden, da dies am meisten Sinn macht. Erläuterung zu jedem einzelnen Modus findet ihr direkt in der Konfigurations-Datei
- Zeile 1029 -> Anzahl der Messpunkte (3 bedeutet ein 3x3 Raster)
- Zeile 1033-1036 -> Hier definiert ihr die äußeren Ecken des Messrasters. Ich habe versucht, die äußersten Kanten anzufahren bzw. auszumessen

Für den ersten Test könnt ihr also obige Zeile anpassen, eine Firmware kompilieren und flashen.

Folgende Tests bieten sich anfangs an:

- M280 P0 S10 (Pin wird ausgefahren)
- M280 P0 S90 (Pin wird eingezogen)
- G28 (Homing sollte wie üblich erfolgen)
- G1 Z20 (Z-Achse anheben)
- G1 X110 Y110 Z150 (Druckkopf mittig und auf Höhe Z=150 posistionieren)
- G29 (Achse fährt auf den ersten Messpunkt (X10 Y10) , der Pin wird ausgefahren und der Druckkopf fährt runter)

Beim ersten Runterfahren des Druckkopfs kann man den Servo Pin des BLTouch eindrücken, um die Funktion zu testen. Wenn der Druckkopf danach auf den nächsten Messpunkt fährt, dann wird der BLTouch korrekt erkannt und alles ist gut.
**Sollte beim eindrücken des Pins nichts passieren, dann den Drucker SOFORT ausschalten**