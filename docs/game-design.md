# Turm der Prüfungen – Game Design Document

Dec 9, 2026 · @Simon

## Vision

Turm der Prüfungen ist ein gemütlicher 2D-Top-Down-Dungeon-Crawler: Man lebt in einer Stadt am Fuß eines Turms mit 100 Ebenen und kämpft sich Ebene für Ebene nach oben. Die Stadt wächst mit dem eigenen Fortschritt.

**Design-Säulen**

- **Gemütlich trifft Abenteuer:** Die Stadt ist warm und sicher, der Turm ist spannend. Beides wechselt sich ständig ab.
- **Jeder Ausflug lohnt sich:** Auch ein kurzer Turmbesuch bringt Material, Gold oder Fortschritt.
- **Die Welt reagiert:** Neue Läden, NPCs und Gebiete schalten sich durch Fortschritt frei.
- **Datengetrieben:** Neue Ebenen, Gegner, Items und Orte entstehen über Daten, nicht über neuen Code.

**Stil:** Warme, gesättigte Pixel-Art im Geist moderner Life-Sim-Spiele (Referenz für die Stimmung: Stardew Valley, Witchbrook, Haunted Chocolatier). Eigene Assets, nichts aus diesen Spielen übernommen.

**Tech-Stack:** Phaser 3, TypeScript, Vite. Läuft im Browser. Entwicklung mit Codex, eigene Assets in Aseprite.

**Kampf:** Echtzeit, mit Ausweichrolle und Skills auf der Hotbar.

## Kern-Loop

Der Spieler pendelt zwischen Turm und Stadt. Jeder Durchlauf macht ihn stärker und öffnet den Weg zur nächsten Ebene.

1. In der Gildenhalle einen Auftrag vom Gildenbrett annehmen
2. Über die Treppe und das große Tor in den Turm
3. Räume säubern, Boss besiegen, Gold, Material und Ausrüstung sammeln
4. Über Portal, Rückkehrrolle oder Teleportkristall zurück in die Stadt
5. Verkaufen, Tränke herstellen lassen, Ausrüstung schmieden, Talente vergeben
6. Auftrag abgeben, Gildenrang steigt, nächste Ebene wird erreichbar

Ziel: Ein Durchlauf von Stadt zu Stadt dauert 10 bis 20 Minuten.

## Welt

Die Welt besteht aus Gebieten, die über Kartenränder (Edge-Warps) verbunden sind. Innenräume sind eigene Maps, die man über Türen betritt und verlässt.

### Stadt

| Viertel | Lage | Orte |
| --- | --- | --- |
| Zentrum | Norden | Turm mit Gildeneingang, Turmplatz mit Brunnen |
| Handwerksviertel | Westen | Schmiede, Ausrüstungsladen, Lager, Schreinerei (gesperrt) |
| Marktviertel | Osten | Kräuterstube, Taverne, Marktstände und Ausfallstraße zum Hof |
| Wohnviertel | Süden | Nachbarhäuser, kleiner Park. Das frühere Spielerhaus ist ein nicht betretbares Wohnhaus. |
| Stadttor | Süden | Die Startstraße liegt davor. Der Weg durch den Torbogen ist frei. |

### Gebiete außerhalb

| Gebiet | Lage | Inhalt | Zugang |
| --- | --- | --- | --- |
| Trainingsgelände | Nordwesten | Übungspuppen, Zielscheiben und Skills ohne EXP | Offen |
| Wald | Westen | Kräuter, Holz, Bach und versteckter Pfad | Offen |
| Alter Hof | Östlich vom Turm, über die Marktstraße | Hofhaus, verwildertes Feld und Wasser | Außengelände ab Spielbeginn offen. Haus mit Miras Schlüssel. |
| See mit Steg | Hinter dem Hof an dessen östlichem Rand | Später: Angeln | Gesperrt |
| Südliche Felder | Hinter der Startstraße | Später: Anbau | Gesperrt |
| Streuobstgarten | Südwesten | Heckenbeeren und Ada | Offen |

### Dein Hof

- Die Straße vom Turmplatz nach Osten ist ab Spielbeginn frei. Feld, Teich und Hofplatz können ohne Schlüssel erkundet werden.
- Am Eingang steht: „Verlassen. Anfragen bei der Gilde.“ Sobald du den Schlüssel hast, steht dort „Hof von <Spielername>“.
- Die Haustür bleibt bis zur Schlüsselübergabe verschlossen. Beim Türgriff siehst du einen Hinweis auf Staub und ein altes Bett. Ein Seitenfenster gibt einen kurzen Blick ins Hofhaus frei, ohne dass du es betrittst.
- Das Hofhaus hat ein schiefes Dach, Löcher, gesprungene Scheiben und eine verwitterte Tür. Drinnen stehen ein altes Bett und die gemeinsame Lagertruhe. Es gibt Spinnweben und eine Pfütze.
- Rundherum liegen Unkraut, Steine, Baumstümpfe, ein kaputter Zaun und Wasser am Rand. Das Feld ist **30 × 20 Tiles** groß. Die Fläche ist für den späteren Anbau vorgesehen. Gärtnern geht noch nicht.
- Das Bett speichert und lässt dich am nächsten Morgen aufwachen. Die Truhe teilt ihren Inhalt mit dem Stadtlager.
- Bei alten Spielständen zieht das bisherige Zuhause auf den Hof um. Fortschritt und Lagerinhalt bleiben erhalten.

| Hauszustand | Stand |
| --- | --- |
| Kaputt | Startzustand |
| Repariert | Für spätere Aufträge vorbereitet |
| Ausgebaut | Für spätere Schreinerei-Aufträge vorbereitet |

### Offene Gildenhalle (Turm, Ebene 0)

- Eingang, Empfang, Gildenbrett, Speisesaal, offene Küche und Kaminecke liegen in einer Halle von etwa **40 × 30 Tiles**.
- Die breite Treppe führt zu Fuß auf die Galerie. Dort stehen Benno, das Tor zu Ebene 1, der Reisekristall und die Fortschrittstafel.
- Man kann unter der Galerie hindurchlaufen. Oben begrenzen Brüstung und Kanten den Weg. Die Kamera folgt ohne Schnitt; beim Wechsel steht kurz der Bereichsname im Bild.
- Nur am Stadtausgang und am Dungeon-Tor verlässt man die Halle regulär. Der aktivierte Reisekristall bleibt eine Abkürzung nach Brückenrast.
- Ohne gewählte Klasse bleibt Tor I verschlossen. Die Tagesabläufe laufen weiter.

## Turm

Der Turm hat 100 Ebenen. Jede Ebene besteht aus 4 bis 6 Kampfräumen und einem Bossraum. Checkpoint-Ebenen liegen bei 5, 10, 20, 30 und so weiter.

**Raumregeln**

- Räume werden bei jedem Betreten aus Vorlagen der Ebene zusammengestellt
- Türen schließen sich beim Kampf und öffnen sich, wenn alle Gegner besiegt sind
- Gelegentlich Truhen, kleine Chance auf einen Geheimraum hinter einer rissigen Wand
- Nach jedem Boss: Portal zurück zur Gilde oder Treppe zur nächsten Ebene

**Ebenen 1 bis 5**

| Ebene | Name | Gegner | Boss | Material |
| --- | --- | --- | --- | --- |
| 1 | Schleimgewölbe | Grüner, blauer, roter Schleim | Königsschleim: Sprungangriff, teilt sich bei 50 % | Schleimgel |
| 2 | Pilzgrotte | Pilzlinge mit verlangsamenden Sporen | Alter Morchel: beschwört Pilzlinge, Sporenring | Sporenpulver |
| 3 | Fledermaushöhle | Fledermäuse, Steinkäfer (vorne gepanzert) | Höhlenwächter-Käfer: Ansturm, an Wänden kurz betäubt | Fledermausflügel, Käferpanzer |
| 4 | Irrlichtgang | Irrlichter (Fernkampf), Stachelfallen | Laternengeist: Licht- und Schattenphase, Fackeln im Raum | Irrlichtstaub |
| 5 | Erster Checkpoint | wie Ebene 4, stärker | Wächter-Golem: langsame, schwere Angriffe | Golemkern |

**Checkpoint-Halle (Ebene 5)**

- Sicherer Raum ohne Gegner
- Teleportkristall: einmal aktivieren, danach Reise zwischen Gildenhalle und Ebene 5
- Wandernder Händler und Skill-Lehrer
- Aufstieg zu Ebene 6 braucht Gildenrang E

## Charakter, Klassen und Fortschritt

Man startet als klassenloser Anwärter und wählt die Klasse bei Mira in der Gildenhalle. Ab Ebene 10 oder 20 folgt eine Spezialisierung.

**Stats:** HP, MP, Stärke, Intelligenz, Geschick, Verteidigung, Tempo, Krit-Chance.

| Klasse | Waffe | Start-Skills | Talentzweige | Spezialisierung (später) |
| --- | --- | --- | --- | --- |
| Krieger | Schwert und Schild | Schwung im Bogen, Schildstoß | Angriff, Verteidigung | offen |
| Magier | Stab | Arkaner Stoß, Frostgeschoss | Arkan, Frost | Feuer, Eis oder Blitz |
| Jäger | Bogen | Pfeil, Mehrfachschuss | Präzision, Beweglichkeit | offen |

**Fortschritt**

- Level-Up: Stats steigen nach Klassen-Daten, dazu 1 Talentpunkt
- Talentbaum pro Klasse mit 6 bis 8 Knoten in zwei Zweigen (Taste K)
- Neue Skills schalten sich bei bestimmten Stufen frei, Hotbar 1 bis 4 frei belegbar
- Gildenrang F, E, D und so weiter steigt durch Aufträge und schaltet höhere Ebenen frei

## Kampf

Der Kampf ist Echtzeit und soll sich knackig anfühlen: Jeder Treffer gibt klares Feedback, jeder Gegnerangriff ist vorher erkennbar.

**Steuerung**

| Aktion | Taste |
| --- | --- |
| Bewegen | WASD |
| Angriff | Linksklick oder J, Fernkampf zielt zur Maus |
| Ausweichrolle | Leertaste oder Shift, Unverwundbarkeit, Cooldown ca. 0,8 s |
| Skills | 1 bis 4 |
| Trank | Q |
| Interagieren | E |

**Game Feel**

- Hitstop ca. 50 ms, weißer Hit-Flash, Rückstoß, Partikel, Schadenszahlen (Krit gelb und größer)
- Screen Shake nur bei Krits und Boss-Treffern
- Gegner kündigen Angriffe ca. 0,4 s vorher an, Flächenangriffe mit Warnmarkierung am Boden
- Eingabepuffer für Angriffe, kurze Unverwundbarkeit nach Treffern
- Kurze Zeitlupe beim Boss-Kill

**Tod und Rückkehr**

- Bei 0 HP: Erwachen in der Gildenhalle, 10 % Gold verloren, die Hälfte des Materials der aktuellen Ebene verloren
- Rückkehrrolle vom Alchemisten bringt ohne Verlust zurück zur Gilde

## Ausrüstung, Loot und Wirtschaft

Gold kauft Grundbedarf, aber echter Fortschritt braucht Material aus dem Turm. Das verbindet Stadt und Turm.

**Ausrüstung**

- Slots: Kopf, Brust, Beine, Füße, Haupthand, Nebenhand, Ring, Amulett
- Angelegte Ausrüstung ist am Sprite sichtbar (Paper-Doll)
- Seltenheit: Gewöhnlich, Ungewöhnlich, Selten, Episch, Legendär
- Werte leicht zufällig (z. B. Angriff 8 bis 11), ab Selten 1 bis 2 Bonus-Eigenschaften (z. B. +5 % Krit, +10 MP)
- Upgrade-Stufen +0 bis +10

**Läden**

| Ort | Funktion |
| --- | --- |
| Ausrüstungsladen | Kaufen und verkaufen, Angebot skaliert mit höchster Ebene |
| Schmiede | Upgrades für Gold und Material der passenden Ebene, Erfolgschance sinkt ab +5 |
| Alchemist | Tränke kaufen oder aus Material und Waldkräutern herstellen, Rückkehrrolle |
| Taverne | Ausruhen, Gerüchte |
| Küchentheke Gildenhalle | Essen mit kurzem Buff |
| Wandernder Händler (Checkpoints) | Kleines Sortiment mit einem besonderen Item |

Alle Preise, Drops und Werte stehen in einer zentralen Balance-Datei. Rucksack-Ausbau und Lager stehen im Abschnitt „Inventar und Lager“.

**Balance-Ziele**

- Ebene 1 ist mit Startausrüstung schaffbar
- Ebene 3 braucht ein Upgrade oder Stufe 4 bis 5
- Ebene 5 braucht gezielte Vorbereitung (Tränke, Waffe +2 oder +3)

## Inventar und Lager

Die Tasche begleitet die Figur in den Turm. Die Truhe im Hofhaus und das Lager im Handwerksviertel greifen auf denselben Vorrat zu.

| Rucksack | Plätze | Preis für den Ausbau |
| --- | ---: | ---: |
| Starttasche | 24 | – |
| Ausbaustufe 1 | 30 | 65 G |
| Ausbaustufe 2 | 36 | 140 G |
| Ausbaustufe 3 | 48 | 260 G |

| Regel | Wert |
| --- | ---: |
| Stapel für stapelbare Gegenstände | höchstens 99 |
| Ausrüstung | 1 Stück pro Platz |
| Gemeinsames Lager | 80 Plätze insgesamt |
| Beute, die nicht mehr in die Tasche passt, bleibt am Boden | 60 s |

**Tasche und Gegenstände**

- Mit **I** öffnet sich die Tasche. Die Tabs heißen **Alles**, **Ausrüstung**, **Verbrauchbares**, **Material** und **Quest-Items**.
- **Sortieren** ordnet zuerst nach Typ, dann nach Seltenheit, dann nach Name. Favoriten bleiben an ihrem Platz und lassen sich nicht verkaufen.
- Ziehen verschiebt Gegenstände. **Shift + Ziehen** fragt nach der Teilmenge eines Stapels. Auf dem Touchscreen gibt es dafür **Teilen**.
- Der Tooltip zeigt Name, Seltenheit, Typ, Werte, Boni, Schmiedestufe und Verkaufswert. Bei Ausrüstung zeigt er den Vergleich: Grün ist besser, Rot schlechter. Materialien nennen ihre Werkstätten.
- Rechtsklick öffnet die passenden Aktionen. Doppelklick legt Ausrüstung direkt an. Ab **Selten** fragt das Spiel beim Ausziehen und Ablegen nach.
- Tränke lassen sich auf den Schnellzugriff **Q** oder **R** ziehen.
- Ist die Tasche voll, bleibt Beute ab dem ersten gescheiterten Aufheben 60 Sekunden liegen. Kurz vor dem Verschwinden blinkt sie. Der Hinweis „Tasche voll“ erscheint einmal, auch wenn mehrere Gegenstände liegen bleiben. Selbst abgelegte Gegenstände bleiben ebenfalls 60 Sekunden liegen.

**Lager und Werkstätten**

- Die Truhe im Hofhaus und das Stadtlager zeigen denselben Bestand. Einlagern und Entnehmen geht per Klick oder Ziehen.
- **Material einlagern** verschiebt nur Materialien, die bereits im Lager liegen, solange Platz ist. Favoriten und andere Gegenstände bleiben in der Tasche.
- Schmiede und Alchemist nutzen Material aus Tasche und Lager automatisch für Upgrades und Rezepte. Das Material muss nicht vorher abgeholt werden.
- Tasche, Rucksack-Ausbau, Favoriten, Schnellzugriff und Lager bleiben im Spielstand erhalten.

**Entwicklermodus (F2):** Inventar füllen oder leeren und Taschengröße setzen. „Zum Hof teleportieren“ und „Hof-Schlüssel geben“ sind getrennte Aktionen.

## Charaktererstellung

Das Spiel beginnt vor dem Stadttor. Nach der Charaktererstellung kannst du sofort selbst loslaufen.

**Ablauf**

1. Titelbildschirm mit dem Turm im Hintergrund, Wolken ziehen vorbei: Neues Spiel, Fortsetzen, Optionen
2. Figur gestalten: links große animierte Vorschau (in 4 Richtungen drehbar), rechts die Optionen
3. Auf der Straße vor dem Stadttor erscheint der Hinweis „Melde dich bei der Gilde im Turm an.“ Die Straße und der Marker führen zur Gilde.
4. Bei Mira melden und eine Klasse wählen. Danach erhältst du den Hofschlüssel. Er öffnet nur das Hofhaus. Den Hof selbst kannst du vorher erkunden.
5. „Dein neues Zuhause“ führt zum Hof im Osten. Der Auftrag endet beim Betreten des Hofhauses.

**Optionen beim Gestalten**

| Option | Auswahl |
| --- | --- |
| Name | Freitext, max. 12 Zeichen |
| Hautton | 6 Töne |
| Frisur | 8 Varianten |
| Haarfarbe | 8 Farben |
| Augenfarbe | 5 Farben |
| Kleidungsfarbe Startoutfit | 4 Farben |
| Herkunft | Bauernkind (+5 HP), Bücherwurm (+5 MP), Straßenkind (+3 % Tempo) |

Dazu ein Zufalls-Button. Alle Optionen sind Paper-Doll-Schichten, damit die Figur im Spiel genauso aussieht wie in der Vorschau.

**Klassenwahl bei Mira**

- Drei Klassenkarten nebeneinander: animierte Vorschau der eigenen Figur mit Startausrüstung, Stat-Balken, Start-Skills, ein Satz zum Spielstil
- Bestätigung mit kurzer Zeremonie (Licht-Effekt, Rang F wird vergeben)
- Klassenwechsel bis Stufe 5 kostenlos bei Mira, danach nicht mehr

## Audio

Musik und Geräusche tragen einen großen Teil der gemütlichen Stimmung. Jedes Gebiet hat eine eigene Musik und Umgebungsgeräusche.

**Musik**

| Stück | Einsatz | Stimmung |
| --- | --- | --- |
| Titel | Titelbildschirm | ruhig, etwas episch |
| Stadt Tag | Stadt, Viertel | fröhlich, Akustikgitarre, Flöte |
| Stadt Nacht | Stadt ab 20 Uhr und bis 02 Uhr | ruhig, Spieluhr, Piano |
| Gildenhalle | Turm Ebene 0 | lebhaft, Tavernen-Feeling |
| Wald | Wald | luftig, Natur |
| Turm Ebene 1 bis 2 | Dungeon | geheimnisvoll, nicht bedrohlich |
| Turm Ebene 3 bis 5 | Dungeon | dunkler, mehr Spannung |
| Boss | Bossräume | schnell, treibend |
| Checkpoint | Checkpoint-Hallen | erleichtert, warm |

**Effekte**

- Schritte je nach Untergrund (Gras, Stein, Holz)
- Türen, Kistentruhen, Einsammeln, Gold, Level-Up, Kauf, Schmieden (Erfolg und Fehlschlag)
- Kampf: Schwung, Zauber, Pfeil, Treffer, Krit, Ausweichrolle, Gegner-Warnung, Gegner-Tod
- UI: Fenster öffnen und schließen, Hover, Klick, Dialog-Tippgeräusch je NPC

**Umgebung:** Vögel am Tag, Grillen in der Nacht, plätschernder Brunnen (räumlich, lauter in der Nähe), Kaminfeuer in der Gildenhalle, Tropfen und Wind im Turm.

**Technik**

- Weiche Überblendung (ca. 1 s) beim Gebietswechsel
- Lautstärkeregler für Gesamt, Musik, Effekte und Umgebung in den Optionen
- Musik wird in Dialogen leicht abgesenkt
- Nur frei lizenzierte Audio-Dateien (z. B. CC0), jede Quelle in einer CREDITS.md vermerkt

## Tag/Nacht und Leben in der Stadt

Die Stadt verändert sich sichtbar über den Tag. Die Spieluhr und der Wochentag stehen beim Gold.

| Regel | Wert |
| --- | --- |
| Ein Spieltag | 20 Minuten aktive Spielzeit, von 06:00 bis 02:00 Uhr |
| Schlafen | Bett im Hofhaus. Es ist danach 06:00 Uhr. |
| Um 02:00 Uhr im Freien | Du wachst im Hofhaus auf, vor der Schlüsselübergabe in der Gildenhalle. Du verlierst 5 % deines Goldes (mindestens 1 G, wenn du Gold hast). |
| Um 02:00 Uhr drinnen | Ein neuer Tag beginnt ohne Goldverlust. |

- In Stadt, Wald, Trainingsgebiet und sicheren Innenräumen läuft die Uhr. In Turmkammern und am Checkpoint pausiert sie.
- Spielmenüs halten die Zeit an. Schlafen speichert und füllt LP und MP auf.
- Die Woche hat sieben Tage. Jahreszeiten kommen später.

**Stadtlicht und Stadtgärten im Playtest**

| Ort | Blumen und Laternen |
| --- | --- |
| Turmplatz | Helle Steinbeete mit Rosen und Lavendel. Hohe Bronzelaternen am Platz und am Gildeneingang. |
| Markt | Terrakottagefäße, kräftige Blüten und dunkle Eisenlaternen. |
| Wohnviertel und Lindenpark | Holzbeete, lockere Wildblumen und niedrigere Gartenlaternen. |

- **L** oder **Pause → Lichtstimmung** wechselt zwischen **Automatisch**, **Tageslicht** und **Abendblau**. Die Auswahl bleibt gespeichert.
- Im Abendblau zeichnen Laternen warme Lichtflecken auf den Weg. Fenster und Kamin leuchten. Der Brunnen und der Teich spiegeln Licht.
- Figuren, Wege und Schilder bleiben lesbar. Die Option **Weniger Bewegung** beruhigt flackerndes Licht.
- Die Umschaltung ist rein visuell. Sie ändert weder Uhrzeit noch Ladenzeiten, NPCs oder Kampfwerte.

**Automatischer Tag/Nacht-Ablauf**

| Tageszeit | Uhrzeit | Wirkung |
| --- | --- | --- |
| Morgen | 6 bis 9 Uhr | Roségoldenes Licht |
| Tag | 9 bis 17 Uhr | Helle Farben |
| Abend | 17 bis 20 Uhr | Warmes Orange und lange Schatten |
| Nacht | 20 bis 02 Uhr | Kühles Blau. Laternen und Fenster leuchten. |

**Öffnungszeiten**

| Ort | Geöffnet |
| --- | --- |
| Schmiede | 09:00 bis 17:00 |
| Ausrüstung, Markt | 08:00 bis 18:00 |
| Elvas Kräuterstube | 08:00 bis 19:00 |
| Goldene Laterne | 12:00 bis 01:00 |
| Zusätzliche Samstagsstände | Samstag, 08:00 bis 18:00 |

- Die sechs wichtigen Figuren wechseln zwischen Arbeit, Mittagspause, Taverne und Nachtquartier. Mira ist für neue Anwärter am Empfang zu finden.
- Am Turmplatz ist mittags mehr los. Abends kommen mehr Gäste in die Taverne.
- An geschlossenen Läden stehen die Öffnungszeiten. Die Türen führen nicht hinein.
- Später: Wetter wie Regen und Nebel.

## NPCs und Beziehungen

Sechs Personen haben eigene Freundschaften. Im Figurenfenster findest du ihre Porträts, Herzen und entdeckten Lieblingsgeschenke.

| Person | Wo du sie oft findest | Vorteile |
| --- | --- | --- |
| Mira | Gildenempfang | Boss-Tipps und zusätzliche Gildenaufträge |
| Jora | Schmiede | Rabatt und bessere Erfolgschance bei Aufwertungen |
| Elva | Kräuterstube | Alternative Rezepte für Heil-, Mana- und Ausweichtränke |
| Greta | Goldene Laterne | Spezialgerichte und länger anhaltende Stärkungen |
| Benno | Galerie am ersten Tor | Turmgeschichten und Hinweise auf Geheimräume |
| Pip | Trainingsgelände | Kleine Aufträge und Geschichten. Ein Turmbegleiter ist später möglich. |

| Freundschaft | Wert |
| --- | ---: |
| Ein Herz | 20 Punkte, maximal 10 Herzen |
| Erstes Gespräch pro Tag | +4 Punkte |
| Lieblingsgeschenk | +12 Punkte |
| Gemocht / neutral | +8 / +3 Punkte |
| Unbeliebt | −4 Punkte |
| Lange nicht gesprochen oder beschenkt | Nach 5 Tagen ohne Kontakt −2 Punkte je weiterem Tag |
| Herz-Szenen | Bei 2, 4, 6 und 8 Herzen |

- Ein Geschenk pro Person und Spieltag. Die Reaktion verrät, ob die Person es mag.
- Figuren können dich um Material bitten, etwa Jora um Käferpanzer. Diese Bitten sind unabhängig vom Gildenbrett.
- Szenen warten am passenden Ort, bis du sie ansiehst. Jede Szene wird nur einmal abgeschlossen.
- Gespräche reagieren auf Tageszeit, Wochentag, Herzen, erreichte Ebene und aktive Aufträge.

## UI, HUD und Design System

Die gesamte Oberfläche ist ein Pixel-Overlay im Spiel, nicht HTML um das Spielfeld herum. Es gibt nur eine Schriftfamilie (Pixel- oder Bitmap-Font).

**HUD**

- Oben links: Name und Stufe, HP, MP, EXP, darunter Ort und aktive Quest
- Oben rechts: Gold, Uhrzeit und Wochentag
- Unten mittig: Hotbar mit Skills 1 bis 4 und Trank (Q), Cooldowns sichtbar
- Unten rechts: Minimap mit Gebietsname, Spielerpfeil, Gebäude-Icons, Ausgängen, Questziel
- Alle Elemente mit gleichem Randabstand, nichts wird am Bildrand abgeschnitten

**Fenster und Tasten**

| Taste | Fenster |
| --- | --- |
| I | Tasche mit Gegenstands-Tabs und Sortierung |
| C | Figur mit Paper-Doll, Stats, Beziehungen |
| K | Talente |
| J | Aufträge |
| M | Weltkarte mit Fog of War |
| N | Minimap ein/aus |
| Esc | Pause, Optionen |
| L | Tageslicht und Abendblau umschalten |
| F1 | UI-Galerie (Entwicklung) |
| F2 | Debug-Menü (Entwicklung) |

**Komponenten:** Panel (9-Slice), Button mit Zuständen, Inventar-Slot mit Seltenheitsrahmen, Tooltip mit Stat-Vergleich, Dialogbox mit Namensschild und Tippeffekt, Leisten für HP, MP, EXP und Boss-HP, Toast-Meldungen, Fenster mit Tabs. Alle Farben, Abstände und Rahmen kommen aus Design-Tokens.

## Art- und Asset-Spezifikation

Alle Grafiken folgen einem festen 16px-Grid, damit Platzhalter und eigene Assets aus Aseprite 1:1 austauschbar sind.

**Grundregeln**

- PNG mit Transparenz, keine Kantenglättung, ganzzahlige Skalierung
- Warme Palette, Outline in dunklem Braun statt Schwarz
- Dateinamen in kebab-case, alles unter /public/assets/
- Aseprite-Export als Sprite Sheet + JSON mit benannten Animationen (z. B. walk-down, idle-left)

**Formate**

| Typ | Größe | Ordner |
| --- | --- | --- |
| Tiles | 16x16, als Tileset-Sheet | /assets/tiles/ |
| Spieler und NPCs | 16x32 pro Frame | /assets/characters/ |
| Kleine Gegner | 16x16 | /assets/enemies/ |
| Bosse | 32x32 oder 48x48 | /assets/enemies/ |
| Item- und Skill-Icons | 16x16 (Skills auch 24x24) | /assets/ui/icons/ |
| UI-Panels | 9-Slice, z. B. 48x48 mit 16px-Rändern | /assets/ui/ |
| Portraits für Dialoge | 48x48 | /assets/portraits/ |

**Animationen für Figuren:** Zeilen = Richtung (unten, links, rechts, oben). Idle 2 Frames, Laufen 4, Angriff 3, Treffer 1.

**Paper-Doll:** Jede Schicht (body, hair, head, chest, legs, feet, weapon-main, weapon-off) ist ein eigenes Sheet mit exakt demselben Layout wie der Körper. Beispiel: chest/leather-armor.png.

**Gegner:** Idle 4 Frames, Bewegung 4, Angriffs-Ankündigung 2, Tod 4.

## Technik und Architektur

Phaser 3 mit TypeScript und Vite. Spielinhalte liegen als Daten in /src/data, die Logik liest sie nur.

- **Daten:** Items, Klassen, Skills, Gegner, Loot-Tabellen, Ebenen, Raumvorlagen, Läden, NPCs, Dialoge, Aufträge
- **Maps:** MapRegistry mit Größe, Layern, Kollision, Objekten, NPCs, Spawnpunkten. Türen sind Warps, Gebietsübergänge sind Edge-Warps
- **Übergänge:** Fade zu Schwarz ca. 250 ms, Spieler steht am Ziel-Spawn in der richtigen Blickrichtung
- **Kamera:** folgt dem Spieler mit Lerp, stoppt an Map-Rändern, kleine Räume zentriert
- **Rendering:** pixelArt, roundPixels, Y-Sortierung, Culling außerhalb der Kamera
- **Minimap:** wird pro Gebiet einmal aus den Map-Layern erzeugt und gecacht
- **Balance:** alle Zahlen in einer zentralen Balance-Datei
- **Spielstand:** localStorage mit Versionsnummer: Gebiet, Position, Inventar, Fortschritt, erkundete Bereiche, Beziehungen, Uhrzeit
- **Debug-Menü (F2):** Schnelle Testaktionen bleiben verfügbar.
- **Entwickler-Konsole (^ / Backtick):** Öffnet ein Pixel-Panel, pausiert das Spiel und sperrt Spieleingaben. Pfeiltasten holen frühere Befehle zurück. Tab ergänzt Befehle und IDs.
- **Dev-Spielstände:** Speichern und Laden in eigenen Test-Slots. Ein Reset braucht eine Bestätigung. Der öffentliche Build ignoriert den URL-Schalter und enthält keine Konsole.
- **Testszenarien:** Frischer Start, Mira, Treppe zu Ebene 5, Hof, Nachtstadt und Endgame. [Befehlsübersicht und Startanleitung](dev-console.md).
- **Doku für Codex:** AGENTS.md (Architektur, Konventionen, Start), /docs/game-design.md (dieses Dokument), /docs/assets.md

## Roadmap und offene Fragen

Phase 1 bis 8 sind im HTML-Playtest umgesetzt. Inventar und Stadtgärten sind ebenfalls fertig. Neuer Einstieg, eigener Hof und die offene Gildenhalle ersetzen die frühere Fassung.

| Etappe | Inhalt | Stand |
| --- | --- | --- |
| Phase 1 | Stadt, UI-Design-System, Charakter, Ausrüstung | Fertig |
| Phase 2 | Betretbare Orte, Gildenhalle, Turmtor, Kampf auf Ebene 1 | Fertig |
| Phase 3 | Größere Welt mit Vierteln und Gebieten, Minimap, Weltkarte | Fertig |
| Phase 4 | Kern-Loop, Kampfgefühl, Ebenen 1 bis 5, Checkpoint, Loot, Talente, Gildenrang | Fertig |
| Phase 5 | Titelbildschirm, Charaktererstellung, Klassenwahl-Zeremonie | Fertig |
| Inventar-Update | Tasche, Rucksack-Ausbau, Lager, Materialzugriff | Fertig |
| Phase 6 | Musik, Effekte, Umgebungsgeräusche und Audio-Optionen | Fertig |
| Stadtgärten und Licht | Blumenbeete, Laternen, manuelle Lichtstimmung | Fertig |
| Phase 7 | Spieluhr, automatischer Tag/Nacht-Wechsel, Öffnungszeiten und NPC-Tagesabläufe | Fertig |
| Phase 8 | NPC-Beziehungen, Geschenke, Gefallen und Herz-Szenen | Fertig |
| Hof-Umbau | Start vor dem Stadttor, frei zugänglicher Hof, Hofhaus mit Schlüssel und offene Gildenhalle | Fertig |

| Entwickler-Konsole | Hilfe, Verlauf, ID-Vervollständigung, Test-Slots und sechs Szenarien | Fertig |

**Später:** Ebenen 6 bis 10 und weitere Checkpoints, Spezialisierungen, Wetter und Jahreszeiten, Angeln am See, Hofreparaturen, Gärtnern auf dem Hof, Felder, Begleiter im Turm, eigene Assets für alle Platzhalter.

**Offene Fragen**

- [ ] Spezialisierungen für Krieger und Jäger festlegen
- [ ] Gibt es Romanzen bei NPCs oder nur Freundschaft?
- [ ] Kann Pip als Begleiter in den Turm mitkommen?
- [ ] Story: Warum gibt es den Turm, und was wartet auf Ebene 100?
- [ ] Zielplattform langfristig nur Browser oder auch Desktop (z. B. mit Electron oder Tauri)?
