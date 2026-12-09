# Entwickler-Konsole

## Starten

| Fassung | Start | Verhalten |
| --- | --- | --- |
| HTML-Dev-Build | Datei öffnen | Konsole und F2 sind sofort verfügbar. |
| Quellpaket lokal | `npm run dev` | Öffnet einen lokalen Dev-Server auf Port 5173. |
| Localhost mit URL-Schalter | `npm run dev:query`, dann `http://127.0.0.1:5173/?dev=1` öffnen | Ohne Parameter bleiben Konsole und F2 aus. |
| Produktion (GitHub Pages) | Öffentliches Spiel öffnen | Auch mit `?dev=1` keine Konsole und kein F2. Der Build enthält keine Konsolen-Module. |

**^** auf deutscher bzw. **`** auf US-Tastatur öffnet und schließt die Konsole. **Esc** schließt sie ebenfalls. Das Spiel pausiert, bis sie geschlossen ist. **↑/↓** durchläuft den gespeicherten Befehlsverlauf. **Tab** ergänzt Befehle und Argumente. Bei mehreren Treffern zeigt Tab die Auswahl; weitere Tab-Schritte wechseln durch die Treffer.

Befehle wirken nur auf den Dev-Spielstand. Beim ersten Start kann der lokale Dev-Build den vorhandenen Spielstand kopieren. Danach speichert er getrennt. Ein gespeicherter Test-Slot wird mit `load <slot>` zum aktiven Dev-Spielstand. `reset` fragt nach Bestätigung mit `reset confirm`. Benannte Slots bleiben dabei erhalten. `state` zeigt den aktiven Stand als kopierbares JSON.

## Befehlsübersicht

| Syntax | Funktion | Beispiel |
| --- | --- | --- |
| `help [befehl]` | Alle Befehle oder die Hilfe zu einem Befehl anzeigen. | `help give` |
| `god` | Unverwundbarkeit umschalten | `god` |
| `heal` | HP und MP auffüllen und kampfbereit machen | `heal` |
| `speed <faktor>` | Laufgeschwindigkeit einstellen (0,25 bis 8) | `speed 3` |
| `noclip` | Durch Wände laufen (Kartenränder bleiben begrenzt) | `noclip` |
| `level <n>` | Spielerstufe direkt setzen (1 bis 99) | `level 8` |
| `exp <n>` | Erfahrung geben und reguläre Stufenaufstiege auslösen | `exp 250` |
| `class <id>` | Klasse unabhängig von Mira setzen | `class magier` |
| `talents <n>` | Talentpunkte geben | `talents 5` |
| `give <item> [menge]` | Gegenstand in die Tasche legen | `give schleimgel 4` |
| `gold <menge>` | Gold hinzufügen oder abziehen | `gold -50` |
| `giveset <klasse> <stufe>` | Waffe und sieben weitere Ausrüstungsteile anlegen (Set 1–5) | `giveset krieger 3` |
| `clearinv` | Tasche leeren; gemeinsames Lager bleibt bestehen | `clearinv` |
| `save [slot]` | Spielstand lokal in einem Test-Slot speichern | `save vor-boss` |
| `load [slot]` | Spielstand aus einem Test-Slot laden | `load vor-boss` |
| `reset [confirm]` | Spiel ohne Seitenneuladen zurücksetzen; benötigt Bestätigung | `reset confirm` |
| `state` | Aktuellen Spielstand als kopierbares JSON ausgeben | `state` |
| `fps` | Anzeige für FPS, Framezeit und Weltstatus umschalten | `fps` |
| `ui` | UI-Galerie mit Pixel-Komponenten und Menülinks öffnen | `ui` |
| `zoom <faktor>` | Kamerazoom relativ zur normalen Pixelskalierung (0,25 bis 4) | `zoom 1.5` |
| `tp <gebiet> [x y]` | Teleportiert in ein Gebiet, optional zu begehbaren Weltkoordinaten. | `tp hof` |
| `floor <n> [raum]` | Springt zu einer vorhandenen Ebene oder deren Raum. | `floor 3 2` |
| `boss` | Springt zum Bossraum der aktuellen Turmebene. | `boss` |
| `unlock hof\|teleport\|rang <F–A>\|ebene <n>\|alles` | Schaltet vorhandene Zugänge oder Fortschrittsstufen frei. | `unlock rang E` |
| `reveal` | Deckt alle Bereiche im Atlas auf. | `reveal` |
| `spawn <gegner> [anzahl]` | Platziert bis zu 25 Gegner neben der Figur auf freiem Boden. | `spawn green 3` |
| `killall` | Besiegt Gegner im aktuellen Gebiet und erzeugt ihre übliche Beute. | `killall` |
| `hitbox` | Schaltet zwischen Trefferflächen, Kollisionen und Aus um. | `hitbox` |
| `seed <zahl>` | Setzt den festen Dungeon-Seed. Regeneriert eine laufende Ebene. | `seed 2026` |
| `time <hh:mm>` | Setzt die Spieluhr auf eine Uhrzeit. | `time 19:45` |
| `timescale <faktor>` | Ändert nur das Tempo der Spieluhr. 0 pausiert, 1 ist normal. | `timescale 4` |
| `day <n>` | Setzt den Spieltag, gezählt ab Tag 1. | `day 8` |
| `weekday <tag>` | Setzt den Wochentag innerhalb der aktuellen Woche. | `weekday Samstag` |
| `sleep` | Schläft ohne Goldverlust bis zum nächsten Morgen. | `sleep` |
| `hearts <npc> <n>` | Setzt die Herzen einer bekannten Person, ohne Geschenke zu verbrauchen. | `hearts Mira 4` |
| `scene <npc> <herzen>` | Spielt eine vorhandene Herz-Szene gezielt ab. | `scene Mira 2` |
| `quest start\|done\|reset <id>` | Setzt den Zustand eines bekannten Auftrags, ohne Belohnung auszuzahlen. | `quest start slimes` |
| `npcs` | Listet Figuren, aktuelle Positionen und Tagesstationen. | `npcs` |
| `scenario <list\|start\|klassenwahl\|ebene5-bereit\|hof-neu\|nacht\|endgame-test>` | Einen isolierten Test-Spielstand laden oder alle sechs Szenarien anzeigen. | `scenario ebene5-bereit` |

## Schnelltestszenarien

`scenario list` listet alle Vorlagen auf. Laden ersetzt nur den aktiven Dev-Spielstand. Private Test-Slots bleiben erhalten.

| Szenario | Ausgangspunkt |
| --- | --- |
| `start` | Frischer, klassenloser Spieler vor dem Stadttor. |
| `klassenwahl` | Bei Mira am Empfang, bereit für die freie Klassenwahl. |
| `ebene5-bereit` | Stufe 8, +3 Waffe und 5 Heiltränke vor der Treppe zu Ebene 5. |
| `hof-neu` | Schlüssel gerade erhalten, vor dem baufälligen Hofhaus. |
| `nacht` | 22:00 auf dem Turmplatz. Die sechs wichtigen Figuren sind an ihren Abendorten. |
| `endgame-test` | Alle verfügbaren Fortschrittsfunktionen, viel Gold und starke Ausrüstung. |

Die Szenarien stehen im Quellpaket unter `src/data/dev-scenarios/`. Ebenen über 5 und geplante Spielmechaniken werden auch im Endgame-Test nicht vorgetäuscht. `timescale` ändert nur die Spieluhr. `scene` ist eine Vorschau und schreibt keine Belohnung in den Spielstand. `giveset` legt eine echte Waffe mit passender Schmiedestufe und sieben zusätzliche Dev-Teile mit spielwirksamen Boni an.
