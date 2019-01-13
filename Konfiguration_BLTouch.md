# Konfiguration BLTouch

### Was wird benötigt?
- Fertig verdrahteten BLTouch
- Grundkenntnisse in Marlin-Konfiguration
- Grundkenntnnise im Kompilieren der Marlin-Firmware
- Ausdauer, bis die Konfiguration funktioniert ;-)

### Marlin-Konfiguration
Wie in der zugehörigen Readme von mir schon beschrieben, werden für den BLTouch tiefergehende Konfigurationen benötigt, weswegen ich keine vorkompilierten Hex-Files zur Verfügung stelle.
Die Konfiguration in diesem Github-Repo ist auf meinen Anycubic bezogen, welche aber vermutlich auch zum grössten Teil bei allen anderen funktionieren sollten.

Bevor es an die Einstellung des BLTouch geht, prüft bitte folgende Stellen in der Datei Configuration.h:

- Zeile 383-385 -> PID Tuning Nozzle
- Zeile 440-442 -> PID Tuning Heatbed
- Zeile 888-889 -> Maximaler Verfahrweg ab Position 0 (X ist etwas mehr, da ich die Funktion Clean Nozzle nutze)
- Zeile 892-894 -> Offset des Endstops zur Position 0

Bitte prüft diese Einstellungen, kompiliert die Firmware mit diesen Änderungen und prüft dann das Verhalten eures Druckers.
Sollte alles korrekt sein, dann geht es weiter mit den BLTouch-spezifischen Einstellungen.