# Tarkov Extract-Karten

Einfache Karte für neue Spieler in Escape from Tarkov: Map wählen, Season oder Normal, PMC oder Scav, Exits sehen. Die Namen sind die aus dem deutschen Spiel.

- Grüner Punkt: immer offen
- Oranger Ring: braucht etwas, Klick zeigt was
- Weißer Pfeil: Transit in eine andere Map

Seite: https://xsm1le.github.io/tarkov-exits/

## Lokal starten

```bash
python3 -m http.server 8000
```

Dann http://localhost:8000 öffnen. Kein Build, keine Abhängigkeiten.

## Exits ändern

Alles steht in `data/maps.json`, pro Map eine Zeile: `ex` = normale Exits, `sx` = PMC-Exits der PvP-Season (fehlt, wenn die Map keine eigenen Regeln hat), `tr` = Transits. Felder:

| Feld | Bedeutung |
| --- | --- |
| `n` / `d` | Name auf Englisch / Deutsch |
| `s` | `pmc`, `scav` oder `both` |
| `open` | `true` = immer offen |
| `t` | Hinweistext |
| `p` | Spielkoordinaten `[x, z]` |
| `q` | Position direkt in der Zeichnung, statt `p` |
| `f` | Etage, falls nicht die Hauptebene |

Stand der Daten: 29.12.2026, Patch 1.4. Die Season-Regeln stammen aus Spielerberichten und sind teils unbestätigt.

## Quellen und Lizenzen

- `maps/*.svg` außer `EndOfTheLine.svg`: [tarkov-dev-svg-maps](https://github.com/the-hideout/tarkov-dev-svg-maps) von Shebuka u. a., [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de), Farben geändert. Nutzung in Cheat-Software ist laut Urhebern ausdrücklich verboten.
- `maps/Labyrinth.webp`, `maps/Icebreaker.webp`: [re3mr](https://reemr.se), CC BY-NC-SA 4.0, zugeschnitten und verkleinert.
- Exit-Daten: [tarkov.dev](https://tarkov.dev) und [Escape from Tarkov Wiki](https://escapefromtarkov.fandom.com/wiki/Map_of_Tarkov).
- Season-Regeln: [outputlag.com](https://outputlag.com/guides/tarkov-season-2-extracts-gps/).
- Schrift Barlow: SIL Open Font License, siehe `fonts/OFL.txt`.

Die Karten dürfen nur nicht-kommerziell genutzt werden, also ohne Werbung oder Einnahmen.

Inoffizielles Fanprojekt, nicht mit Battlestate Games verbunden.
