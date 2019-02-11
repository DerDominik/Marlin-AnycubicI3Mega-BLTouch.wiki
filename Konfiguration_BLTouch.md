# Konfiguration BLTouch

### Was wird benötigt?
- Fertig verdrahteter BLTouch (siehe vorheriger Punkt im Wiki)
- Grundkenntnisse in Marlin-Konfiguration
- Grundkenntnisse im Kompilieren der Marlin-Firmware
- Notepad++ zum editireren der Konfiguration
- Möglichkeit, um einzelne GCode-Befehle abzusetzen (z.B. Octoprint oder Pronterface)
- Ausdauer, bis die Konfiguration funktioniert ;-)

### Allgemein zum Flashen
Wenn ich weiter unten davon schreibe, dass die kompilierte .hex File geflasht werden, nehmt hier die erzeugte Datei "Marlin.ino.mega.hex"

### Marlin-Konfiguration
Wie in der zugehörigen Readme von mir schon beschrieben, werden für den BLTouch tiefergehende Konfigurationen benötigt, weswegen ich keine vorkompilierten Hex-Files zur Verfügung stelle(n werde).
Die Konfiguration in diesem Github-Repo ist auf meinen Anycubic bezogen, welche aber vermutlich auch zum grössten Teil bei allen anderen funktionieren sollten (abgesehen vom Stepper-Typ, Drehrichtung der Stepper und den PID-Werten)

Bevor es an die Einstellung des BLTouch geht, prüft bitte folgende Stellen in der Datei Configuration.h:

- Zeile 383-385 -> PID Tuning Nozzle
- Zeile 440-442 -> PID Tuning Heatbed
- Zeile 559-569 -> Stepper Typ (Stock Stepper lauten A4988)
- Zeile 857-868 -> Drehrichtung aller Stepper-Motoren
- Zeile 888-889 -> Maximaler Verfahrweg ab Position 0 (X ist etwas mehr, da ich die Funktion Clean Nozzle nutze)
- Zeile 892-894 -> Offset des Endstops zur Position 0

Wenn ihr vorher eure Firmware selber kompiliert habt, dann könnt ihr auch eure Konfiguration mit meiner vergleichen.
Bevor ihr die neue Firmware flasht, lest auch bitte eure aktuellen Firmware-Einstellungen mittels M503 aus und sichert diese auf eurem PC.

Wenn ihr der Meinung seid, dass alle Einstellungen korrekt sind, dann kompiliert die Firmware mit diesen Änderungen, flasht das erzeugte Hex-File und prüft dann das Verhalten eures Druckers.
Zum Testen der Drehrichtung aller Steppermotoren den Druckkopf von Hand mittig positionieren und dann mit GCodes oder dem Drucker-Display vorsichtig mit minimalen Schritten jede Achse einzeln verfahren.
Das Verhalten der Endstops sollte sich nicht geändert haben, aber zur Vorsicht könnt ihr während des Verfahrens ja den Endstop auch mal mit der Hand betätigen.
Sollte alles korrekt sein, dann geht es weiter mit den BLTouch-spezifischen Einstellungen.

### BLTouch-Konfiguration
Folgende Zeilen in der Datei Configuration.h sind zum Einstellen des BLTouch noch notwendig, bzw. müssen auf die eigenen Bedürfnisse angepasst werden:

- Zeile 785 -> Abstand BLTouch zur Nozzle auf der X-Achse (ist der BLTouch links von der Nozzle montiert, hier einen negativen Wert eintragen; ansonsten einen positiven Wert)
- Zeile 786 -> Abstand BLTouch zur Nozzle auf der Y-Achse (da beim Stock Druckkopf der BLTouch Halter nicht anders montiert werden kann, ist hier ein negativer Wert einzutragen)
- Zeile 787 -> Abstand BLTouch zur Nozzle auf der Z-Achse (anfangs erstmal auf 0 einstellen; Einstellung wird hinterher vorgenommen)
- Zeile 982-986 -> Hier könnt ihr das BLTouch Messverfahren auswählen. Ich habe mich für AUTO_BED_LEVELING_BILINEAR entschieden, da dies am meisten Sinn macht. Erläuterung zu jedem einzelnen Modus findet ihr direkt in der Konfigurations-Datei
- Zeile 1029 -> Anzahl der Messpunkte (3 bedeutet ein 3x3 Raster)
- Zeile 1033-1036 -> Hier definiert ihr die äußeren Ecken des Messrasters. Ich habe versucht, die äußersten Kanten anzufahren bzw. auszumessen

**!! Die voreingestellten Werte des Messrasters beziehen sich auf eine Montage des BLTouch-Halters direkt vor der Nozzle (siehe Aufbauplan im Wiki). Solltet ihr einen anderen Halter bzw. Druckkopf verbaut haben, dann müssen die Punkte des Rasters auch angepasst werden !!**

Für den ersten Test könnt ihr also obige Zeile anpassen, eine Firmware kompilieren und flashen.

Danach folgende Schritte durchführen:

- M502 (Einstellung aus Firmware laden)
- M500 (Einstellungen im EEPROM speichern)
- M280 P0 S10 (Pin wird ausgefahren)
- M280 P0 S90 (Pin wird eingezogen)
- G28 (Homing sollte wie üblich erfolgen)
- G1 Z20 (Z-Achse anheben)
- G1 X110 Y110 Z100 (Druckkopf mittig und auf Höhe Z=100 posistionieren)
- G29 (Achse fährt auf den ersten Messpunkt (X10 Y10) , der Pin wird ausgefahren und der Druckkopf fährt runter)

Beim ersten Runterfahren des Druckkopfs kann man den Servo Pin des BLTouch betätigen, um die Funktion zu testen. Wenn der Druckkopf danach auf den nächsten Messpunkt fährt, dann wird der BLTouch korrekt erkannt und alles ist gut.<br>
**!! Sollte beim eindrücken des Pins nichts passieren, dann den Drucker SOFORT ausschalten, bevor ihr in eure Mechanik bzw. das Heatbed fahrt !!**

Wenn es bis hierhin keine Probleme gegeben haben sollte, dann könnt ihr erneut den G29 Befehl ausführen und komplett abschließen lassen.
Hierbei sollte das eingestellte Raster abgefahren werden und jeder einzelne Messpunkt mit dem BLTouch gemessen werden.
Im Anschluss werden die ermittelten Messwerte angezeigt. Zum aktivieren könnt ihr folgenden Befehl absetzen:

- M420 S1

Wenn ihr jetzt z.B. mit dem Druckkopf auf der X-Achse langsam von ganz links nach rechts fahrt, dann solltet ihr an den Z-Kupplungen sehen, dass diese sich leicht mitdrehen (je nach ermitteltem Wert). 


Als nächstest geht es wieder an die Konfiguration der Firmware.
Hier kommentiert ihr die Zeile 909 aus ("//" am Anfang der Zeile einfügen), kompiliert die Firmware neu und flasht diese.<br>
**!! Achtung !! Hiermit wird der Software-Endstop deaktiviert !! Wenn ihr jetzt nicht aufpasst, dann könnt ihr unter Umständen in die Mechanik bzw. das Heizbett fahren !!**

Folgende Schritte ausführen:

- G28 (Homing wird gestartet)
- G1 Z5 (Druckkopf anheben)
- G29 (Messpunkte mit BLTouch anfahren)
- G1 X110 Y110 Z5 (Druckkopf wieder mittig anfahren)
- In langsamen Schritten den Druckkopf absenken, bis ihr die richtige Höhe von Nozzle zum Heizbett erreicht habt (Blatt Papier oder Kassenbon zwischenlegen)
- Mit M114 die aktuelle Position auslesen (die Z-Position ist euer Z-Offset, der für den BLTouch notwendig ist)
- M851 "Z-Wert" eingeben (z.B. M851 Z-0.5)
- M500 (Wert im EEPROM speichern)
- Homing erneut ausführen (G28 und G29)
- G1 X110 Y110 Z5 (Druckkopf wieder mittig anfahren)

Wenn ihr jetzt wieder langsam den Druckkopf absenkt und auf Z=0 fahrt, dann sollte der Abstand wie vorher ermittelt passen.
Passt der Abstand nicht, dann nochmal obige Schritte wiederholen. Evtl. auch wieder M851=0 einstellen.

Seid ihr mit dem Ergebnis zufrieden, dann könnt ihr den M851-Wert direkt in eure Firmware integrieren und auch den Software-Endstop wieder aktivieren.

**!! Achtung !! Der ermittelte Wert sollte eine "gerade" Zahl sein (0,4, 0,5, 0,6, ...) Falls man überhaupt nicht auf einen geraden Wert kommt, dann evtl. am BLTouch Halter mit einer Unterlegscheibe die Höhe ändern !!**


- Zeile 787 -> Obigen ermittelten Wert eintragen
- Zeile 909 -> Aktivieren ("//" wieder entfernen)

Danach wieder kompilieren, flashen und folgende Befehle absetzen:

- M502 (Einstellung aus Firmware laden)
- M500 (Einstellungen im EEPROM speichern)

Danach sollten die Settings alle passen, und ihr könnt die Funktionen nochmal testen.
Zum Nutzen der BLTouch Funktion:

- G29 (nach dem Homing)
- M420 S1 (Mesh Werte aktivieren)

Diese beiden Befehle müssen dann auch in euren Start-GCode übernommen werden.

**Viel Spaß beim Testen und Nutzen des BLTouch**