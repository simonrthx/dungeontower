# Entwickler-Konsole

## Starten

| Fassung | Start | Verhalten |
| --- | --- | --- |
| HTML-Dev-Build | Datei öffnen | Konsole und F2 sind sofort verfügbar. |
| Quellpaket lokal | `npm run dev` | Öffnet einen lokalen Dev-Server auf Port 5173. |
| Localhost mit URL-Schalter | `npm run dev:query`, dann `http://127.0.0.1:5173/?dev=1` öffnen | Ohne Parameter bleiben Konsole und F2 aus. |
| Produktion (GitHub Pages) | Öffentliches Spiel öffnen | Auch mit `?dev=1` keine Konsole und kein F2. Der Build enthält keine Konsolen-Module. |

**DEV** am linken Spielrand öffnet die Konsole per Klick oder Tipp. **^** auf deutscher bzw. **`** auf US-Tastatur öffnet und schließt sie ebenfalls. In der Vorschau ist **DEV** der einfachste Einstieg. Gib zum Beispiel `day 10` ein und drücke **Enter** oder klicke **Ausführen**. **Esc** schließt sie ebenfalls. Das Spiel pausiert, bis sie geschlossen ist. **↑/↓** durchläuft den gespeicherten Befehlsverlauf. **Tab** ergänzt Befehle und Argumente. Bei mehreren Treffern zeigt Tab die Auswahl; weitere Tab-Schritte wechseln durch die Treffer.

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
| `race <id>` | Volk wechseln. Klasse, Herkunft und passendes Aussehen bleiben. IDs: `mensch`, `elf`, `zwerg`. | `race elf` |
| `class <basis>` | Basisklasse im Dev-Spielstand setzen. | `class kleriker` |
| `ascend <aufstieg>` | Aufstieg direkt setzen, ohne Prüfung. Richtet bei Bedarf die zugehörige Basis und Mindeststufe ein. | `ascend druide` |
| `trial <aufstieg>` | Echte Prüfungsarena direkt starten. Auch hier musst du die Aufgabe bestehen. | `trial schurke` |
| `unlock barde` | Greta-Reihe im Dev-Spielstand abschließen. Wählt nicht automatisch den Barden. | `unlock barde` |
| `skillpoints <n>` | Freie Skillpunkte geben. `talents` ist weiterhin ein Alias. | `skillpoints 5` |
| `tier <1–4>` | Baumreihe und Vorgänger ohne Unterricht freischalten. Der Aufstiegsast setzt weiterhin einen Aufstieg voraus. | `tier 3` |
| `respec` | Investierte Punkte kostenlos erstatten; Freigaben bleiben erhalten. | `respec` |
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
| `floor <n> [raum]` | Springt zu Ebene 1 bis 10 oder direkt in einen Raum. | `floor 10 boss` |
| `boss` | Springt zum Bossraum der aktuellen Turmebene. | `boss` |
| `unlock hof\|teleport\|rang <F–A>\|ebene <n>\|barde\|alles` | Schaltet vorhandene Zugänge oder Fortschrittsstufen frei. | `unlock rang E` |
| `reveal` | Deckt alle Bereiche im Atlas auf. | `reveal` |
| `spawn <gegner> [anzahl]` | Platziert bis zu 25 Gegner neben der Figur auf freiem Boden. | `spawn green 3` |
| `killall` | Besiegt Gegner im aktuellen Gebiet und erzeugt ihre übliche Beute. | `killall` |
| `hitbox` | Schaltet zwischen Trefferflächen, Kollisionen und Aus um. | `hitbox` |
| `seed <zahl>` | Setzt den festen Dungeon-Seed. Regeneriert eine laufende Ebene. | `seed 2026` |
| `date <jahreszeit> <tag> [jahr]` | Datum setzen, ohne die Uhrzeit zu ändern. Tag 1–28. Ohne Jahr bleibt das aktuelle Jahr. | `date herbst 16 2` |
| `season <jahreszeit>` | Jahreszeit sofort umschalten. Tag, Jahr und Zeit bleiben. | `season winter` |
| `festival <id>` | Zum Festbeginn springen und direkt am Festort starten. | `festival bluetenfest` |
| `time <hh:mm>` | Setzt die Spieluhr auf eine Uhrzeit. | `time 19:45` |
| `timescale <faktor>` | Ändert nur das Tempo der Spieluhr. 0 pausiert, 1 ist normal. | `timescale 4` |
| `day <n>` | Setzt den Spieltag, gezählt ab Tag 1. | `day 8` |
| `weekday <tag>` | Setzt den Wochentag innerhalb der aktuellen Woche. | `weekday Samstag` |
| `sleep` | Schläft ohne Goldverlust bis zum nächsten Morgen. | `sleep` |
| `hearts <npc> <n>` | Setzt die Herzen einer bekannten Person, ohne Geschenke zu verbrauchen. | `hearts Mira 4` |
| `scene <npc> <herzen>` | Spielt eine vorhandene Herz-Szene gezielt ab. | `scene Mira 2` |
| `quest start\|done\|reset <id>` | Setzt den Zustand eines bekannten Auftrags, ohne Belohnung auszuzahlen. | `quest start slimes` |
| `npcs` | Listet Figuren, aktuelle Positionen und Tagesstationen. | `npcs` |
| `scenario <list\|name>` | Einen isolierten Test-Spielstand laden oder alle Szenarien anzeigen. | `scenario ebene5-bereit` |

## Gegenstände und Truhen

| Syntax | Funktion | Beispiel |
| --- | --- | --- |
| `giveitem <basis> <seltenheit> [itemlevel]` | Würfelt echte Ausrüstung. Ohne Level gilt das aktuelle verfügbare Level, mindestens aber die Schwelle der Seltenheit. | `giveitem ironSword legendär 5` |
| `giveunique <id>` | Gibt einen einzigartigen Fund mit festem Effekt und trägt ihn in die Sammlung ein. | `giveunique uniqueSlimeCrown` |
| `chest <typ>` | Platziert Holzkiste, Eisen-, Gold-, verschlossene oder mythische Truhe bzw. einen Mimic. Öffnen und kämpfen musst du selbst. Schlüsselregeln gelten auch hier. | `chest mimic` |
| `droptest <ebene> <anzahl>` | Zeigt Einzelwürfe und Goldtruhen-Würfe als Häufigkeiten, samt Glückshilfe. Verändert Spielstand und Zufall deiner laufenden Partie nicht. | `droptest 10 1000` |

Truhentypen: `holz`, `eisen`, `gold`, `verschlossen`, `mythisch`, `mimic`. Am einfachsten testest du den Mimic in einer Turmkammer. Für die mythische Truhe bildet die Konsole die Loot-Regeln ab Ebene 10 nach, ohne höhere Ebenen freizuschalten.

## Hof und Gärtnern

| Syntax | Funktion | Beispiel |
| --- | --- | --- |
| `ach list [kategorie]` | Zeigt Erfolge und Fortschritt, optional gefiltert. | `ach list turm` |
| `ach unlock <id>` | Schaltet einen Erfolg im Dev-Spielstand frei. | `ach unlock <id>` (Tab für IDs) |
| `ach reset` | Setzt den sichtbaren Erfolgsstand zurück; bereits abgeholte Belohnungen werden nicht erneut vergeben. | `ach reset` |
| `stats` | Gibt alle gespeicherten Statistiken als Text aus. | `stats` |
| `stat <id> <wert>` | Setzt einen Statistikzähler und wertet die Erfolge neu aus. | `stat tower.kills 1000` |
| `record reset` | Setzt die Bestwerte im Dev-Spielstand zurück. | `record reset` |
| `onboarding reset` | Setzt den Wochenführer auf Tag 1. Datum, Hof und abgeholte Beilagen bleiben erhalten. | `ach list [kategorie]` | Zeigt Erfolge und Fortschritt, optional gefiltert. | `ach list turm` |
| `ach unlock <id>` | Schaltet einen Erfolg im Dev-Spielstand frei. | `ach unlock <id>` (Tab für IDs) |
| `ach reset` | Setzt den sichtbaren Erfolgsstand zurück; bereits abgeholte Belohnungen werden nicht erneut vergeben. | `ach reset` |
| `stats` | Gibt alle gespeicherten Statistiken als Text aus. | `stats` |
| `stat <id> <wert>` | Setzt einen Statistikzähler und wertet die Erfolge neu aus. | `stat tower.kills 1000` |
| `record reset` | Setzt die Bestwerte im Dev-Spielstand zurück. | `record reset` |
| `onboarding reset` |
| `onboarding day <1–7>` | Setzt nur den Führerstand, ohne das Spiel-Datum zu wechseln. | `onboarding day 4` |
| `hints reset` | Stellt bekannte Hinweise zum erneuten Anzeigen bereit. Der Schalter in den Optionen bleibt unverändert. | `hints reset` |
| `weather <art> [morgen]` | Setzt Wetter heute oder morgen. Festtage bleiben trocken; Gewitter, Nebel und Schnee sind saisonal. | `weather regen morgen` |
| `fish <id>` | Gibt einen Fisch als Item. Größenrekorde entstehen nur beim echten Fang. | `fish fishEel` |
| `recipes all` | Lernt alle Kochrezepte im Dev-Spielstand. Die Hofküche setzt den Ausbau weiter voraus. | `recipes all` |
| `grow [tage]` | Lässt lebende Pflanzen sofort wachsen. Ohne Angabe: 1 Tag. Der Kalender und Bauaufträge bleiben unverändert. | `grow 7` |
| `water` | Gießt alle gehackten Felder für den aktuellen Tag. | `water` |
| `repair <stufe>` | Setzt den Reparaturstand ohne Kosten und Wartezeit. | `repair repariert` |
| `scenario farm-test` | Repariertes Haus, vorbereitete Beete, Werkzeuge, Turmbeete und Saatgut aller Jahreszeiten. | `scenario farm-test` |

Mit `sleep` verarbeitest du den nächsten tatsächlichen Morgen: Pflanzen, Reparaturen und Versand.

## Schnelltestszenarien

`scenario list` listet alle Vorlagen auf. Laden ersetzt nur den aktiven Dev-Spielstand. Private Test-Slots bleiben erhalten.

| Szenario | Ausgangspunkt |
| --- | --- |
| `start` | Frischer, klassenloser Spieler vor dem Stadttor. |
| `klassenwahl` | Bei Mira am Empfang, bereit für die freie Klassenwahl. |
| `ebene5-bereit` | Stufe 8, +3 Waffe und 5 Heiltränke vor der Treppe zu Ebene 5. |
| `ebene10-bereit [paladin\|zauberer]` | Stufe 20, Aufstiegsklasse, +6 Ausrüstung und Vorräte vor der echten Treppe zu Ebene 10. Standard: Paladin. |
| `angel-test` | Sommerabend im Regen am Nebelweiher, Angel und Köder ausgerüstet. |
| `hof-neu` | Schlüssel gerade erhalten, vor dem baufälligen Hofhaus. |
| `farm-test` | Direkt am vorbereiteten Hofacker, mit repariertem Haus und Saatgut für alle vier Jahreszeiten. |
| `nacht` | 22:00 auf dem Turmplatz. Die sechs wichtigen Figuren sind an ihren Abendorten. |
| `endgame-test` | Alle verfügbaren Fortschrittsfunktionen, viel Gold und starke Ausrüstung. |
| `volk-test` | Drei Figuren mit Ausrüstung stehen in der Gildenhalle nebeneinander. Mit E wechselst du den Vorschauzustand. |
| `schule-test` | Magier auf Stufe 10, freie Punkte, Gold und Unterrichtsmaterial. Start vor dem Magierturm. |
| `aufstieg-bereit` | Stufe 15, Rang D und direkt vor Mira. Standard: Krieger. Eine andere Basis ist optional, etwa `scenario aufstieg-bereit kleriker`. |

### Klassenschulen testen

`scenario schule-test` lässt die Baumstufen zunächst gesperrt. Geh durch die Tür und sprich mit der Schulleitung. Mit `sleep` verarbeitest du das bezahlte Training am nächsten Morgen. `tp kampfschule`, `tp magierturm`, `tp jaegerhuette` und `tp tempeldeslichts` öffnen die echten Schulräume.

### Wetter und Angeln testen

Wetterarten: `sonnig`, `bewölkt`, `regen`, `gewitter`, `nebel`, `schnee`. Im Turm wirkt kein Wetter. In `scenario angel-test` öffnet **E** am Steg das Angelspiel. **I → Sammlung → Fischbuch** zeigt tatsächliche Fänge.

### Feste testen

Gültige Jahreszeiten: `fruehling` (auch `frühling`), `sommer`, `herbst`, `winter`. Die Fest-Szenarien öffnen das Fest in einem frischen Teststand mit Hofschlüssel, Gold und kleinen Vorräten. Die Uhr bleibt an der Startzeit stehen. Mit `timescale 1` läuft sie weiter.

| Fest-ID für `festival <id>` | Szenario | Beginn |
| --- | --- | --- |
| `bluetenfest` | `scenario fest-bluetenfest` | Frühling 13, 09:00 |
| `turmlauf` | `scenario fest-turmlauf` | Sommer 15, 09:00 |
| `laternennacht` | `scenario fest-laternennacht` | Sommer 28, 19:00 |
| `erntefest` | `scenario fest-erntefest` | Herbst 16, 09:00 |
| `geisternacht` | `scenario fest-geisternacht` | Herbst 27, 18:00 |
| `sternenfest` | `scenario fest-sternenfest` | Winter 25, 09:00 |

Die Szenarien stehen im Quellpaket unter `src/data/dev-scenarios/`. Ebenen ab 11 sind auch im Endgame-Test nicht spielbar. Mit `tp windmarkt` prüfst du die sichere Halle; `droptest 10 1000` zeigt auch die mythischen Würfe. `timescale` ändert nur die Spieluhr. `scene` ist eine Vorschau und schreibt keine Belohnung in den Spielstand. `giveset` legt eine echte Waffe mit passender Schmiedestufe und sieben zusätzliche Dev-Teile mit spielwirksamen Boni an.
