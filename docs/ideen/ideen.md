# Survive – Ideensammlung Inhalt

## Grundrichtung

- Story-getrieben statt Vampire-Survivors-Wellen: Der Spieler erkundet eine größere Welt.
- Gegner kommen vor allem aus Hinterhalten.

## Items

- Arten: Verbrauchsgüter (Heiltrank, Essen), Ausrüstung (Waffen, Rüstung), Story-Gegenstände
  (Briefe, Schlüssel).
- Truhen als Tiled-Objekte mit `type` „chest“, Inhalt per Property (umgesetzt).
- Besser über Tiled Custom Types: Rust-Komponente `Chest` mit `Reflect` registrieren, über das
  Feature `user_properties` von `bevy_ecs_tiled` als JSON exportieren und in Tiled unter View →
  Custom Types Editor → Import einlesen.
- Item-Werte zentral festlegen, umgesetzt in `assets/items.ron` ([items.md](../items.md)). Die
  Truhe verweist nur auf den Grundtyp. Eigene Werte in Tiled nur für Einzelstücke (Story-Waffen).
- Grundtyp und Stufe trennen: eine Stufentabelle multipliziert die Grundwerte.

## Gebiets-Level und Loot

- Gebiets-Zonen in Tiled mit der Property `level`.
- Alles, was dort spawnt (Gegner, Truhen), übernimmt das Level.
- Gegner haben Loot-Tabellen (z. B. 30 % Heiltrank, 10 % Waffe). Die Stufe ergibt sich aus dem
  Gebiets-Level, mit etwas Zufall nach oben.
- Das Level skaliert auch die Gegnerwerte.

## Grafik

- Das Tileset ersetzen, weil die Lizenz unklar ist. Tileset und Figuren am besten aus einem Pack.
- Quellen: Kenney (CC0), itch.io-Packs, LPC auf OpenGameArt (CC-BY-SA/GPL).
- SVG wäre möglich über `bevy_svg`, `bevy_vello` oder Rastern mit `resvg`. Für Animation und
  Pixel-Look sind PNG-Spritesheets einfacher.
- Entschieden: Figuren bekommen Skeletal-Animation statt Spritesheets, da Einzelbilder zu groß
  werden. Kein Spine: Die Lizenz der Runtimes passt nicht zu einem Open-Source-Spiel.
- Entschieden: Die Perspektive ist die schräge des Tilesets (Boden von oben, Wände von vorn).
  Figuren werden deshalb in Blender als 3D-Modelle aus einfachen, einfarbigen Teilen gebaut und
  einmal animiert; das Exportskript projiziert sie für 8 Richtungen in diese Ansicht, als starre
  2D-Teile. Im Spiel bleibt alles 2D. Ein anderer Blickwinkel heißt nur, die Skripte neu laufen
  zu lassen. Die Sicht wird für eine ganze Figur an ihren Füßen abgefragt. Details in
  `docs/architecture/figure.md`.

## Inventar

Die erste Version ist umgesetzt ([items.md](../items.md)). Ideen für danach:

- Kein festes Limit: Das Inventargewicht zählt zur Masse des Spielers. Er wird träger und schwerer
  wegzuschubsen. Die natürliche Grenze entsteht über die Stärke.
- Überladung macht auch langsamer. `Strength` begrenzt nur die Kraft: Ein schwererer Spieler
  beschleunigt langsamer, erreicht aber dieselbe Höchstgeschwindigkeit. Deshalb wird zusätzlich
  die `DesiredVelocity` des Spielers mit dem Gewicht herunterskaliert.
- Jedes Item hat einen Wert, sodass Verkaufen oder Verarbeiten immer etwas bringt. Unnützes wirft
  man daher nicht weg, sondern macht es zu Geld oder Material.
- Zerlegen direkt im Inventar statt eines Mülleimers: Ein Button macht aus dem Item Material, ohne
  Händler oder Werkbank. So wird man Items überall los, und die Karte füllt sich nicht mit
  liegengelassenen Items. Verkaufen kommt mit den Händlern dazu.
- Aufheben per Taste (E) für das nächste Item in Reichweite, dazu der Mausklick. Automatisch beim
  Drüberlaufen nur für Typen, die das in der Definition erlauben (leichte wie Tränke).
  Selbst abgelegte Items hebt das automatische Aufheben erst wieder auf, wenn der Spieler sich
  einmal außer Reichweite entfernt hat, sonst ließe sich nichts ablegen.
- Icons statt der Platzhalterfarbe, Ausrüstung wirkt auf Kampfwerte.

## Offene Punkte

- **Licht und Sicht:** Sieht der Spieler beleuchtete Bereiche außerhalb seiner Sicht, etwa ein
  Lagerfeuer hinter einer Wand? Und zählt ein Gegner im Dunkeln als sichtbar? Davon hängt ab, wo
  nachts gespawnt werden darf.

## Mögliche Reihenfolge

Jeder Schritt baut auf dem vorherigen auf:

1. Große Welt aus mehreren Karten (umgesetzt)
2. Hinterhalte und Aktivierungsradien, Spawnen außer Sicht (umgesetzt)
3. Flowfield-Optimierung (umgesetzt)
4. Items und Inventar (erste Version und Benutzen umgesetzt, offen: Gewicht als Masse)
5. Truhen (umgesetzt) und Gebiets-Level
6. Speicherpunkte und Speichern

Grafik (Sprites, neues Tileset) und Licht laufen unabhängig nebenher.
