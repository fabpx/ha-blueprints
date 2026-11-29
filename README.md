# Home Assistant Blueprints

Eine Sammlung von Home-Assistant-Automations-Blueprints.

## Automations

### Robot Vacuum - Room Lights Follow the Robot

**File:** `automations/robot_vacuum_room_lights.yaml`

Während der Saugroboter reinigt, geht das Licht in dem Raum an, in dem er sich
gerade befindet. Verlässt er den Raum, bekommen die Lampen nach einer
einstellbaren Zeit ihre ursprüngliche Helligkeit, Farbe und ihren Effekt zurück
und gehen wieder aus, wenn sie vorher aus waren. Präsenz-Automationen werden
während der Reinigung pausiert.

- Beliebig viele Räume, zugeordnet über den Raumnamen **oder** die Raum-ID aus der Karte
- Pro Raum: Lampen, Helligkeit, „nur Helligkeit“ oder „Helligkeit + Farbe“,
  optionaler Effekt/Szene und Präsenz-Automationen
- Merkt sich den Ursprungszustand jeder Lampe, auch Farbe/Helligkeit/Effekt von
  Lampen, die vorher **aus** waren
- Lichtgruppen werden in einzelne Lampen aufgelöst, jede Lampe wird einzeln
  zurückgesetzt
- Ausschalt- und Einschaltverzögerung gegen Flackern an Türschwellen
- Gemeinsam genutzte Lampen (z. B. offener Wohn-/Essbereich) bleiben beim
  Raumwechsel an
- Prüft die Raumnamen gegen die Karte und meldet Tippfehler
- Zeitfenster, Wochentage, „nur bei Dunkelheit“, Helligkeitssensor, eigene Bedingungen
- Präsenz-Automationen werden nach einem HA-Neustart automatisch reaktiviert
- Eigene Aktionen bei Start und Ende, Sicherheits-Abbruch bei hängendem Roboter

Entwickelt für die Dreame-Vacuum-Integration (`vacuum.*`, `sensor.*_current_room`,
`camera.*_map`). Andere Integrationen funktionieren, sofern es einen Sensor mit
dem aktuellen Raum gibt.

Mindestversion: Home Assistant 2025.4.

📖 **[Ausführliche Dokumentation](docs/robot_vacuum_room_lights.md)**: Einrichtung,
Funktionsweise, bekannte Grenzen und FAQ.

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/fabpx/ha-blueprints/blob/main/automations/robot_vacuum_room_lights.yaml)

> **Import-Hinweis:** Beim manuellen Import die URL der Blueprint-**Datei** verwenden
> (`https://github.com/fabpx/ha-blueprints/blob/main/automations/robot_vacuum_room_lights.yaml`),
> nicht die Repository-Adresse, sonst endet der Import in einem YAML-Fehler.
> Am einfachsten den Button oben nutzen.

## Updates

In Home Assistant unter **Einstellungen → Automatisierungen & Szenen → Blueprints**
beim Blueprint auf **⋮ → Blueprint erneut importieren** klicken. Bestehende
Automationen bleiben erhalten und nutzen danach die neue Version.
