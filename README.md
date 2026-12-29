# Tarkov Extract-Karten

Interaktive Karte für Escape from Tarkov. Links schaltet man Kategorien an und aus: Exits, Transits, Spawns, Bosse, Loot, Quests, Schlüsseltüren, Minen. Beim Start sind nur Exits und Transits an. Die Namen sind die aus dem deutschen Spiel.

- Grüner Punkt: Exit, immer offen
- Oranger Ring: Exit, braucht etwas, Klick zeigt was
- Weißer Pfeil: Transit in eine andere Map

Seite: https://xsm1le.github.io/tarkov-exits/

## Lokal starten

```bash
python3 -m http.server 8000
```

Dann http://localhost:8000 öffnen. Kein Build, keine Abhängigkeiten.

## Daten ändern

`data/maps.json`, eine Zeile pro Map: `ex` = normale Exits, `sx` = PMC-Exits der PvP-Season (fehlt, wenn die Map keine eigenen Regeln hat), `tr` = Transits, `labels` = Ortsnamen.

| Feld | Bedeutung |
| --- | --- |
| `n` / `d` | Name auf Englisch / Deutsch |
| `s` | `pmc`, `scav` oder `both` |
| `open` | `true` = immer offen |
| `t` | Hinweistext |
| `p` | Spielkoordinaten `[x, z]` |
| `q` | Position direkt in der Zeichnung, statt `p` |
| `f` | Etage, falls nicht die Hauptebene |

`data/poi/<map>.json`: alle anderen Marker, nach Kategorie. Positionen sind `[x, z]` oder `[x, z, Etage]` in Spielkoordinaten, die Etage ist der Index in `floors`. Die Kategorien selbst stehen in `index.html` in `CATS`.

Quest-Haken und eigene Marker liegen nur im Browser des Besuchers (localStorage).

Stand der Daten: 29.12.2026, Patch 1.4. Die Season-Regeln stammen aus Spielerberichten und sind teils unbestätigt.

## Quellen und Lizenzen

- `maps/*.svg` außer `EndOfTheLine.svg`: [tarkov-dev-svg-maps](https://github.com/the-hideout/tarkov-dev-svg-maps) von Shebuka u. a., [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de), Farben geändert. Nutzung in Cheat-Software ist laut Urhebern ausdrücklich verboten.
- `maps/Labyrinth.webp`, `maps/Icebreaker.webp`: [re3mr](https://reemr.se), CC BY-NC-SA 4.0, zugeschnitten und verkleinert.
- Exits, Spawns, Loot, Quests: [tarkov.dev](https://tarkov.dev) und [Escape from Tarkov Wiki](https://escapefromtarkov.fandom.com/wiki/Map_of_Tarkov).
- Season-Regeln: [outputlag.com](https://outputlag.com/guides/tarkov-season-2-extracts-gps/).
- Schrift Barlow: SIL Open Font License, siehe `fonts/OFL.txt`.

Die Karten dürfen nur nicht-kommerziell genutzt werden, also ohne Werbung oder Einnahmen.

Inoffizielles Fanprojekt, nicht mit Battlestate Games verbunden.
