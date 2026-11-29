# Robot Vacuum – Room Lights Follow the Robot

[← zurück zur Übersicht](../README.md)

## Einrichtung

1. Blueprint über den Button in der README importieren.
2. Neue Automation aus dem Blueprint erstellen.
3. **Saugroboter**: Vacuum-Entität, Raumsensor und (optional) die Karten-Kamera
   auswählen, z. B. `vacuum.roboter`, `sensor.roboter_current_room`, `camera.roboter_map`.
4. **Räume**: Mit „Hinzufügen“ einen Eintrag pro Raum anlegen:

| Feld | Bedeutung |
|---|---|
| Raum | Name wie in der App (`Küche`) oder Raum-ID aus der Karte (`5`). Mehrere mit Komma: `3, 5` |
| Lampen | Einzelne Lampen und/oder Lichtgruppen |
| Helligkeit | Helligkeit während der Reinigung |
| Steuerung | „Nur Helligkeit“ oder „Helligkeit + Farbe“ |
| Farbe | Farbe bei „Helligkeit + Farbe“ |
| Effekt/Szene | Optional. Exakt wie in `effect_list` der Lampe, z. B. `Daylight` |
| Präsenz-Automationen | Werden während der Reinigung pausiert |

### Raum-IDs finden

Unter **Entwicklerwerkzeuge → Zustände** die Karten-Entität (`camera.*_map`) öffnen.
Im Attribut `rooms` stehen alle Räume mit `room_id` und `name`. IDs sind robuster
als Namen, weil sie sich beim Umbenennen in der App nicht ändern.

Ist ein eingetragener Raum nicht in der Karte zu finden, erscheint beim Start
der Reinigung eine Benachrichtigung mit allen verfügbaren Räumen.

## Funktionsweise

### Ablauf

1. **Start**: Der Roboter wechselt auf `cleaning` und die Aktivierungsbedingungen
   sind erfüllt (Zeitfenster, Wochentage, Dunkelheit, Lux, eigene Bedingungen).
   Der Zustand aller Lampen wird gemerkt, die Präsenz-Automationen werden pausiert.
2. **Raum betreten**: Nach der optionalen Einschaltverzögerung gehen die Lampen
   mit den eingestellten Werten an.
3. **Raum verlassen**: Nach der Verzögerung (Standard 20 s) bekommen die Lampen
   ihre ursprünglichen Werte zurück und gehen aus, wenn sie vorher aus waren.
   Kehrt der Roboter vorher zurück, bleibt das Licht einfach an.
4. **Ende**: Erreicht der Roboter einen der Endzustände (Standard: angedockt
   oder Leerlauf), werden nach der Verzögerung alle Lampen zurückgesetzt. Nach
   einer weiteren Wartezeit (Standard 60 s) werden die Präsenz-Automationen
   wieder eingeschaltet, aber nur die, die vorher an waren.

Auf dem Rückweg zur Station bleibt das Licht standardmäßig unverändert.
Optional kann es dem Roboter auch dort folgen.

### Ursprungswerte ausgeschalteter Lampen

Home Assistant kennt Helligkeit, Farbe und Effekt einer **ausgeschalteten**
Lampe nicht. Deshalb wird eine ausgeschaltete Lampe beim Betreten des Raums
zuerst ohne Parameter eingeschaltet. Sie leuchtet dann kurz in ihrem letzten
Zustand, der gemerkt wird. Erst danach wird auf die Saugroboter-Einstellung
umgestellt. Beim Zurücksetzen bekommt die Lampe genau diese Werte zurück und
wird danach wieder ausgeschaltet.

Dieses Verhalten lässt sich abschalten. Dann werden beim Zurücksetzen die
Ersatzwerte (Helligkeit, Farbtemperatur) gesetzt.

### Lichtgruppen

Gruppen, deren Mitglieder in Home Assistant sichtbar sind (Attribut `entity_id`,
z. B. Lichtgruppen-Helfer), werden in einzelne Lampen aufgelöst. Jede Lampe
wird einzeln gemerkt und zurückgesetzt, eingeschaltet wird aber weiterhin über
die Gruppe.

Gruppen ohne sichtbare Mitglieder (z. B. Hue-Räume) werden wie eine einzelne
Lampe behandelt. Beim Start erscheint dazu ein Hinweis.

### Effekte

Ist für einen Raum ein Effekt eingetragen, bekommen alle Lampen, die diesen
Effekt kennen, den Effekt statt einer Farbe. Beim Zurücksetzen wird der
vorherige Effekt wiederhergestellt. Hatte die Lampe vorher keinen Effekt, wird,
falls vorhanden, ein neutraler Eintrag wie `None`, `Off`, `Solid` oder `Normal`
gesetzt.

## Bekannte Grenzen

- Wird Home Assistant während einer Reinigung neu gestartet oder die Automation
  gespeichert/neu geladen, geht der gemerkte Zustand verloren. Die Lampen werden
  dann nicht zurückgesetzt. Präsenz-Automationen werden nach einem Neustart
  automatisch wieder eingeschaltet (abschaltbar).
- Ausgeschaltete Lampen leuchten beim Betreten des Raums kurz in ihrem alten
  Zustand auf (siehe oben).
- Manche Lampen merken sich im ausgeschalteten Zustand keinen Effekt.
- Während eine Reinigung läuft (inkl. der Wartezeit bis zur Reaktivierung der
  Präsenz-Automationen), wird ein erneuter Start ignoriert.

## FAQ

**Das Licht geht nicht an.**
Prüfen, ob der Raumname exakt dem Zustand des Raumsensors entspricht, oder die
Raum-ID verwenden. Außerdem die Aktivierungsbedingungen prüfen. In der
Automations-Ablaufverfolgung (Trace) sieht man, an welcher Stelle abgebrochen wurde.

**Das Licht flackert beim Durchfahren des Flurs.**
Die Einschaltverzögerung auf einige Sekunden stellen.

**Das Licht geht schon an, wenn der Roboter zur Station zurückfährt.**
„Licht folgt auch auf dem Rückweg zur Station“ deaktivieren.

**Der Roboter fährt zwischendurch zum Entleeren/Laden zurück.**
„Kehrt zur Station zurück“ nicht als Endzustand auswählen. Dann bleibt das
Licht während der Zwischenfahrt unverändert.
