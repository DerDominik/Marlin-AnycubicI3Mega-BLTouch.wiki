# Kalibrieren XYZ-Achse

### Allgemein
Der Titel mag etwas irreführend sein, da es in diesem Teil des Wiki's eher theoretisch wird. Ich weiß, dass viele in den Facebook-Gruppen bzw. auch einige Seiten auf den magischen XYZ-Calibration Cube schwören..
Aber, um es mal deutlich zu machen..

**!! Der XYZ-Cube ist absoluter Blödsinn !!**

Warum behautpte ich, dass der Cube totaler Blödsinn ist, obwohl doch so viele drauf schwören?<br>
Das ganze ist eigentlich ganz einfach zu erklären.
Mit diesem Cube messe/kalibriere ich nur einen bestimmten Druckweg, in diesem Fall 20mm.
Sobald ich dann aber mal, zum Beispiel, einen Würfel mit 100 oder gar 200mm Kantenlänge drucke, dann wird der ermittelte Wert wieder danebenliegen.

Wenn man die X-, Y-, oder Z-Achse "richtig" kalibrieren möchte, dann macht man das über den realen Verfahrweg.<br>
Wie wird der reale Verfahrweg gemessen?<br>
Eigentlich auch ganz einfach. Ich positioniere den Druckkopf bzw. das 
Heizbett und nehme mir einen Messpunkt, zum Beispiel am Rahmen/Gehäuse. Danach verfahre ich die Achse um, zum Beispiel, 100mm.
Danach messe ich erneut und vergleiche die Differenz von Ist- und Soll-Wert.

### Einfachere Ermittlung
#### X- und Y-Achse
Den realen Verfahrweg messen hört sich eigentlich schon recht einfach an, aber es geht noch einfacher.<br>
Wie, fragt ihr euch jetzt sicherlich?<br>
Ganz einfach. Bei einem Drucker haben wir mechanische Festwerte zum ermitteln. Wir benötigen hierzu folgende Werte:

- Vollschritte des Motors für eine 360° Umdrehung<br>
Bei einem Anycubic sind Standard NEMA17 mit 1,8° Drehwinkel verbaut, was 200 Vollschritte ergibt -> 360° / 1,8° = 200 Schritte
- Anzahl Microschritte des Stepper-Treibers<br>
Bei den Steppern am Anycubic werden 16 Schritte verwendet
- Zahnriementeilung<br>
Beim Anycubic haben wir einen GT2 Riemen -> Wert 2
- Zähnezahl der Riemenscheibe<br>
Und hier wurden Scheiben mit 20 Zähnen verbaut

Wie bringen wir das jetzt zusammen?<br>
Auch wieder ganz einfach, und zwar mit folgender Formel:<br>
**Schritte pro mm = (Vollschritte  pro  Umdrehung * Anzahl Mikroschritte) / (Zahnriementeilung * Zähnezahl)**<br>
Mit den obigen Werten bekommen wir also folgendes Ergebnis:<br>
(200*16)/(2x20) = 80

Wer schonmal den M92 Wert ausgelesen hat, dem wird dieser Wert bekannt vorkommen, denn 80 ist der Default Wert für die X- und Y-Achse.
Letztendlich heißt das, dass im Normalfall die X- und Y-Achse gar nicht kalibriert werden muss.

Was kann also sonst die Ursache sein, wenn die Verfahrwege nicht passen sollten?
Eigentlich auch ganz einfach, da wir ja wissen was verbaut ist.

Ursachen könnten also sein:
- Stepper defekt (falsche Einstellung von Vref äußert sich eher im Layer Shift)
- Motor defekt
- zu großes Umkehrspiel beim Zahnriemen (Riemenspannung prüfen)

(..to be continued..)