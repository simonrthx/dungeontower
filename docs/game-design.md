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
5. Verkaufen, Tränke herstellen lassen, Ausrüstung schmieden, Skillpunkte vergeben
6. Auftrag abgeben, Gildenrang steigt, nächste Ebene wird erreichbar

Ziel: Ein Durchlauf von Stadt zu Stadt dauert 10 bis 20 Minuten.

## Welt

Die Welt besteht aus Gebieten, die über Kartenränder (Edge-Warps) verbunden sind. Innenräume sind eigene Maps, die man über Türen betritt und verlässt.

### Stadt

| Viertel | Lage | Orte |
| --- | --- | --- |
| Zentrum | Norden | Turm mit Gildeneingang, Turmplatz mit Brunnen |
| Akademieviertel | Nordwesten, zwischen Turmplatz und Trainingsgelände | Vier Klassenschulen, Übungsplätze und Gärten |
| Handwerksviertel | Westen | Schmiede, Ausrüstungsladen, Lager, Runas Schreinerei |
| Marktviertel | Osten | Kräuterstube, Taverne, Marktstände und Ausfallstraße zum Hof |
| Wohnviertel | Süden | Nachbarhäuser, kleiner Park. Das frühere Spielerhaus ist ein nicht betretbares Wohnhaus. |
| Stadttor | Süden | Die Startstraße liegt davor. Der Weg durch den Torbogen ist frei. |

### Läden und Wegweiser

- Im Spiel stehen keine dauerhaften Textschilder. Kleine Symbole markieren die Türen der Läden. Die Klassenschulen tragen ein Wappen, ihre Flügel kleine Embleme.
- An Kreuzungen stehen kleine Holzpfeile. Mit **E** liest du, wohin sie zeigen. Gebäudenamen erscheinen in Türnähe und auf den Karten. Hinweise zu gesperrten Übergängen erscheinen bei der Interaktion.

| Ort | Schild (ca. 16 × 16 Pixel) |
| --- | --- |
| Schmiede | Amboss |
| Ausrüstung | Schwert |
| Alchemist | Trank |
| Taverne | Krug |
| Lager | Kiste |
| Schreinerei | Säge |
| Gilde | Gildenwappen |

Hofhaus, Taverne, Kräuterstube, Schmiede und Schreinerei haben niedrige, abgeschrägte Außenwände. Fenster werfen Licht auf den Boden. Stoffe, Wandfarben und Material unterscheiden die Räume: Die Taverne ist honigwarm, die Kräuterstube salbeigrün. Die Schmiede hat Steinplatten statt Dielen. Der Durchgang zur Hofküche bleibt nach dem Ausbau offen.

Vor der Schmiede stehen ein Amboss und Material. Aus dem Schornstein steigt Rauch. In Elvas Fenster stehen Flaschen, vor der Tür Kräuterkörbe. An der Taverne stehen Fässer und eine Bank.

### Gebiete außerhalb

| Gebiet | Lage | Inhalt | Zugang |
| --- | --- | --- | --- |
| Trainingsgelände | Nordwesten | Übungspuppen, Zielscheiben und Skills ohne EXP | Offen |
| Wald | Westen | Kräuter, Holz, Bach und versteckter Pfad | Offen |
| Alter Hof | Östlich vom Turm, über die Marktstraße | Hofhaus, verwildertes Feld und Wasser | Außengelände ab Spielbeginn offen. Haus mit Miras Schlüssel. |
| See mit Steg | Östlich vom Hof | Fischer, Angelplätze und Laternennacht | Ganzjährig über den Hof erreichbar |
| Südliche Felder | Hinter der Startstraße | Später: Anbau | Gesperrt |
| Streuobstgarten | Südwesten | Heckenbeeren und Ada | Offen |

### Dein Hof

- Die Straße vom Turmplatz nach Osten ist ab Spielbeginn frei. Feld, Teich und Hofplatz können ohne Schlüssel erkundet werden.
- Am Eingang kannst du das verwitterte Schild mit **E** lesen: „Verlassen. Anfragen bei der Gilde.“ Mit Schlüssel lautet der Text „Hof von <Spielername>“.
- Die Haustür bleibt bis zur Schlüsselübergabe verschlossen. Beim Türgriff siehst du einen Hinweis auf Staub und ein altes Bett. Ein Seitenfenster gibt einen kurzen Blick ins Hofhaus frei, ohne dass du es betrittst.
- Das Hofhaus hat ein schiefes Dach, Löcher, gesprungene Scheiben und eine verwitterte Tür. Drinnen stehen ein altes Bett und die gemeinsame Lagertruhe. Es gibt Spinnweben und eine Pfütze.
- Rundherum liegen Unkraut, Steine, Baumstümpfe, ein kaputter Zaun und Wasser am Rand. Das Feld ist **30 × 20 Tiles** groß. Mit dem Hofschlüssel und Runas Werkzeugen kannst du das Feld räumen und bepflanzen.
- Das Bett speichert und lässt dich am nächsten Morgen aufwachen. Die Truhe teilt ihren Inhalt mit dem Stadtlager.
- Bei alten Spielständen zieht das bisherige Zuhause auf den Hof um. Fortschritt und Lagerinhalt bleiben erhalten.

| Hauszustand | Stand |
| --- | --- |
| Kaputt | Startzustand |
| Repariert | Dach, Fenster, Tür, Zaun und Brunnen fertig |
| Ausgebaut | Zusätzlich ein zweites Zimmer mit Küche |

### Hof reparieren und Gärtnern

**Runas Schreinerei** liegt im Handwerksviertel und öffnet **09:00–17:00**. Wenn dir der Hof gehört, bekommst du Hacke, Gießkanne, Sichel, Axt und Spitzhacke kostenlos. Runa nimmt immer nur einen Bauauftrag an. Der Fortschritt wird am nächsten Morgen sichtbar. Der Hofschlüssel bleibt gültig.

| Auftrag in Reihenfolge | Kosten | Dauer |
| --- | --- | ---: |
| Dach | 45 G, 7 Holz, 2 Schleimgel | 1 Tag |
| Fenster | 32 G, 5 Holz | 1 Tag |
| Tür | 38 G, 6 Holz | 1 Tag |
| Zaun | 50 G, 9 Holz | 1 Tag |
| Brunnen | 64 G, 7 Holz, 2 Käferpanzer | 1 Tag |
| Ausbau | 125 G, 15 Holz, 2 Irrlichtstaub | 2 Tage |

Die Reparaturen ändern auch den Innenraum. Nach dem Ausbau ist das zweite Zimmer mit Küche betretbar. Bei Runa gibt es acht Möbeltypen. Im Hofhaus kannst du sie auf dem Raster setzen, drehen und wieder aufnehmen. Türen, Bett und der Zugang zur Lagertruhe bleiben frei.

**Feldarbeit:** **B** öffnet die Werkzeug- oder Möbelwahl. Draußen bearbeitest du die markierte Kachel mit **F**, Klick oder Tipp. Drinnen kannst du Möbel mit **F** setzen, im Platziermodus mit **R** drehen und mit **X** aufnehmen.

| Aktion | Ausdauer |
| --- | ---: |
| Hacken, Unkraut schneiden oder ein Turmbeet setzen | 2 |
| Baumstumpf fällen oder Stein zerschlagen | 4 |
| Gießen, säen oder ernten | 1 |

Du hast **100 Ausdauer**. Schlafen füllt sie; Essen stellt einen Teil wieder her. Holz, Hofstein und Pflanzenfasern bleiben beim Räumen übrig. Außerhalb der markierten Ackerfläche kannst du nicht hacken. Die Gießkanne reicht für **28 Beete** und lässt sich am Teich oder am reparierten Brunnen auffüllen.

**Anbau:** Säe auf ein gehacktes Beet. Nur gegossene Beete wachsen am Morgen weiter. Reife Pflanzen sind sichtbar. Mehrfachpflanzen bleiben nach dem Ernten stehen und brauchen erneut Wasser. Beim Jahreszeitenwechsel sterben Pflanzen der alten Saison. Regen und Gewitter gießen die Beete automatisch.

| Pflanze | Saison oder Quelle | Tage bis Ernte | Nachwachsen | Versand pro Stück |
| --- | --- | ---: | --- | ---: |
| Radieschen | Frühling | 3 | Einmalig | 9 G |
| Pastinake | Frühling | 4 | Einmalig | 13 G |
| Zuckererbse | Frühling | 5 | 2 Tage | 10 G |
| Erdbeere | Frühling · Samstag | 6 | 3 Tage | 17 G |
| Tomate | Sommer | 5 | 3 Tage | 16 G |
| Sonnenschote | Sommer | 4 | 2 Tage | 12 G |
| Zuckermelone | Sommer | 7 | Einmalig | 34 G |
| Sonnenblume | Sommer · Samstag | 6 | Einmalig | 28 G |
| Kürbis | Herbst | 7 | Einmalig | 38 G |
| Rote Bete | Herbst | 4 | Einmalig | 16 G |
| Kastanienbohne | Herbst | 5 | 2 Tage | 13 G |
| Dämmerbeere | Herbst · Samstag | 6 | 3 Tage | 20 G |
| Schneerübe | Winter | 4 | Einmalig | 16 G |
| Winterlauch | Winter | 6 | 3 Tage | 15 G |
| Frostkohl | Winter | 6 | Einmalig | 26 G |
| Eiswurz | Winter · Samstag | 7 | Einmalig | 34 G |
| Rosenmond | Blütenfest · Frühling | 5 | Einmalig | 27 G |
| Silberglanz | Blütenfest · Frühling | 6 | 2 Tage | 32 G |
| Steglilie | Blütenfest · Sommer | 5 | Einmalig | 25 G |
| Schleimbeere | Turm, Ebene 1 | 7 | 2 Tage | 32 G |
| Sporenkappe | Turm, Ebene 2 | 8 | 2 Tage | 38 G |
| Panzerwurz | Turm, Ebene 3 | 8 | Einmalig | 49 G |
| Irrlichtblume | Turm, Ebene 4 | 9 | Einmalig | 59 G |
| Kernfrucht | Turm, Ebene 5 | 10 | Einmalig | 72 G |
| Schriftblüte | Turm, Ebene 6 | 10 | 3 Tage | 83 G |
| Kristallhyazinthe | Turm, Ebene 7 | 11 | Einmalig | 95 G |
| Herzholzbeere | Turm, Ebene 8 | 10 | 3 Tage | 103 G |
| Glutschote | Turm, Ebene 9 | 12 | 2 Tage | 115 G |

Der Markt verkauft Saatgut für die aktuelle Saison. Seltene Sorten gibt es zusätzlich samstags und beim Blütenfest. Turmsamen kommen von Gegnern der passenden Ebene. Sie wachsen ganzjährig, aber nur in einem **Turmbeet** von Runa (**95 G**).

**Ernte nutzen:** In die Versandkiste auf dem Hof geben, verschenken, verkochen oder am Erntefest ausstellen. Die Versandkiste zahlt morgens um **06:00** ab. Lieblingsstücke in der Tasche bleiben geschützt. Ernte aus dem Turm dient als Zutat für stärkere Tränke bei Elva. Die Gildenküche und die Hofküche nach dem Ausbau machen aus der Ernte Mahlzeiten mit Ausdauer und zeitweisen Kampfboni.

### Offene Gildenhalle (Turm, Ebene 0)

- Eingang, Empfang, Gildenbrett, Speisesaal, offene Küche und Kaminecke liegen in einer Halle von etwa **40 × 30 Tiles**.
- Die breite Treppe führt zu Fuß auf die Galerie. Dort stehen Benno, das Tor zu Ebene 1, der Reisekristall und die Fortschrittstafel.
- Man kann unter der Galerie hindurchlaufen. Oben begrenzen Brüstung und Kanten den Weg. Die Kamera folgt ohne Schnitt; beim Wechsel steht kurz der Bereichsname im Bild.
- Nur am Stadtausgang und am Dungeon-Tor verlässt man die Halle regulär. Der aktivierte Reisekristall führt nach Brückenrast und später nach Windmarkt.
- Ohne gewählte Klasse bleibt Tor I verschlossen. Die Tagesabläufe laufen weiter.

## Turm

Der Turm hat 100 Ebenen. Jede Ebene besteht aus 4 bis 6 Kampfräumen und einem Bossraum. Checkpoint-Ebenen liegen bei 5, 10, 20, 30 und so weiter.

**Raumbild**

Tiefe, eingefasste Wände und breite Bodenplatten geben den Kammern mehr Form. Türen, Deckung und Laufwege heben sich vom Boden ab. Farbige Steineinlagen und Materialien unterscheiden die Stockwerke. Die Kampfmitte bleibt ruhig, damit Angriffszeichen, Gegner und Beute gut lesbar sind.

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
- Nach dem Wächter-Golem brauchst du **Gildenrang E**, um Ebene 6 zu betreten.

**Ebenen 6 bis 10**

Der erste Raum stellt die Mechanik ohne Gegner vor. Danach folgen 4 bis 6 Kampfräume und der Bossraum. Ein leuchtender Bodenring oder eine sichtbare Angriffslinie warnt vor schweren Treffern.

| Ebene | Name | Gegner | Boss | Material |
| --- | --- | --- | --- | --- |
| 6 | Versunkene Bibliothek | Fliegende Bücher schießen; Tintenschleime hinterlassen rutschige Pfützen | Der Archivar sucht Deckung an Regalen und beschwört Bücher | Altes Pergament |
| 7 | Kristallminen | Kristallkäfer werfen frontale Geschosse zurück; Grubenwichtel werfen Bomben | Der Kristallgolem zerspringt und sammelt seine Splitter wieder ein | Rohkristall |
| 8 | Wurzelgewölbe | Stationäre Wurzelranken ziehen dich heran; Moosbären halten viel aus | Die Uralte Esche breitet Wurzelfelder aus. Nur der leuchtende Kern ist verwundbar. | Lebensholz |
| 9 | Aschekammern | Glutgeister explodieren beim Tod; Aschenhunde jagen im Rudel | Der Schmiedemeister der Tiefe schlägt Schockwellen und heizt die Kammer auf | Glutstein |
| 10 | Zweiter Checkpoint | Stärkere Gegner aus Ebene 6 bis 9 | Der Wächter der Prüfungen wechselt zwischen Angriffen der vier früheren Bosse | Prüfungssiegel |

| Ebene | Raummechanik |
| --- | --- |
| 6 | Verschiebe Bücherregale. Sie blockieren Geschosse und öffnen den Weg im Rätselraum. |
| 7 | Leuchte Kristalle an, damit du in dunklen Räumen mehr siehst. |
| 8 | Feuer oder ein Schnitt räumt dichte Ranken aus dem Weg. |
| 9 | Meide Lava und heiße Zonen. Feuerresistenz senkt den Schaden. |

Neue Aufträge am Gildenbrett zählen Siege, besiegte Gegner und Material von Ebene 6 bis 10. Die Rangpunkte zählen zum Aufstieg. Jeder neue Boss hinterlässt beim ersten Sieg ein eigenes Unikat. Auf Ebene 6 bis 9 fallen neue Turmsamen. Mythische Ausrüstung und Truhen werden ab Ebene 10 möglich.

| Gildenrang | Rangpunkte |
| --- | ---: |
| E | 10 |
| D | 32 |
| C | 65 |

**Windmarkt: Checkpoint-Halle (Ebene 10)**

- Nach dem Wächter erreichst du die sichere Halle ohne Gegner.
- Aktiviere den Reisekristall, um zwischen Gildenhalle, Brückenrast und Windmarkt zu reisen.
- Der Händler verkauft seltene Ausrüstung und Vorräte ab Ebene 10. Der Skill-Lehrer bietet für jede Aufstiegsklasse eine Meisterform an. Sie teilt sich die Abklingzeit mit der ursprünglichen Fähigkeit.
- Am Schrein kannst du pro Spielwoche ein dämonisches Item kostenlos reinigen.
- Ebene 11 bleibt gesperrt. Am Aufgang steht „Gildenrang C benötigt“.

| Angebot | Wert |
| --- | ---: |
| Meisterform beim Lehrer | 125 G |
| Kostenlose Reinigung im Schrein | 1 pro Spielwoche |
| Glutwachttrank aus Ebene 8 | 44 % weniger Feuerschaden für 110 s |

## Charakter, Klassen und Fortschritt

Man startet als klassenloser Anwärter und wählt bei Mira eine von vier Basisklassen. Bis Stufe 5 kann man sie bei Mira kostenlos wechseln. Der spätere Aufstieg ist endgültig.

**Stats:** LP, MP, Stärke, Intelligenz, Geschick, Verteidigung, Tempo, Krit-Chance.

| Basisklasse | Rolle | Waffen | Einstieg | Zweiter Skill | Dritter Skill | Vierter Skill |
| --- | --- | --- | --- | --- | --- | --- |
| Krieger | Robuster Nahkampf | Schwert und Schild, Axt | Schwung | Schildstoß | Kriegsschrei | Wirbel |
| Magier | Magischer Fernkampf | Stab, Zauberbuch | Arkaner Stoß | Frostgeschoss | Arkane Barriere | Kleiner Meteor |
| Jäger | Beweglicher Fernkampf | Bogen, Armbrust | Pfeil | Mehrfachschuss | Fallen legen | Rückwärtssprung |
| Kleriker | Licht, Heilung, Unterstützung | Streitkolben, Heiligenstab | Lichtschlag | Heilung | Segen | Heiliger Kreis |

### Klassenaufstieg in der Schule

Ab **Charakterstufe 15 und Gildenrang D** verweist Mira auf deine Klassenschule. Vor der Prüfung zeigen die Karten Rolle, Waffen, Skills und ein animiertes Outfit. Die Prüfung beginnt im passenden Flügel. Wer besteht, kehrt in die Schule zurück. Erst die ausdrückliche Bestätigung legt den Aufstieg fest. Die Zeremonie schaltet Outfit und Titel frei. Fehlschläge lassen sich beliebig wiederholen.

Gelernte Basisskills und erlaubte Waffen bleiben. Der Aufstieg öffnet einen dritten Ast mit vier neuen Skills und Zugang zur letzten Unterrichtsstufe. Unpassende Waffen sind im Tooltip rot markiert und lassen sich nicht anlegen. Die erste Waffe aus einer Ausrüstungstruhe passt zur aktiven Klasse. In **C → Klasse** siehst du deine möglichen Aufstiege. **K** öffnet direkt den Skillbaum.

| Basis | Aufstieg | Rolle und neue Waffen | Vier neue Skills |
| --- | --- | --- | --- |
| Krieger | Paladin | Tank, Licht und Heilung · Hammer, Turmschild | Gottesschild, Heiliger Hammer, Aura der Standhaftigkeit, Richtspruch |
| Krieger | Barbar | Schaden und Raserei · Zweihänder, Doppeläxte | Raserei, Sprungangriff, Blutrausch, Erdspalter |
| Magier | Zauberer | Elementarschaden · Elementstab | Feuerball, Eissturm, Kettenblitz, Elementwechsel |
| Magier | Nekromant | Beschwörung und Flüche · Sense, Knochenstab | Skelett beschwören, Seuchenfluch, Lebensentzug, Knochenwall |
| Jäger | Waldläufer | Fernkampf mit Tierbegleiter · Langbogen | Wolfsbegleiter, Durchschuss, Pfeilregen, Ruf der Wildnis |
| Jäger | Schurke | Nahkampf und Tarnung · Dolche | Schattenschritt, Tarnung, Giftklinge, Meuchelstoß |
| Kleriker | Mönch | Faustkampf und Ki · Faustwaffen, Kampfstab | Ki-Schlag, Hundert Fäuste, Innere Ruhe, Windtritt |
| Kleriker | Druide | Natur und Verwandlung · Naturstab, Sichel | Dornenranken, Bärengestalt, Heilender Hain, Wurzelfessel |
| Jede | Barde (geheim) | Lieder, Buffs und Debuffs · Laute | Kriegslied, Ballade der Heilung, Dissonanz, Zugabe |

Der Zauberer wechselt mit **Elementwechsel** zwischen Feuer, Eis und Blitz. Das ersetzt die alte Magier-Spezialisierung. Alte Spielstände bleiben **Magier**. Die alte Spezialisierung wird entfernt und zählt nicht als Aufstieg.

| Prüfung | Ziel | Zeitlimit |
| --- | --- | ---: |
| Paladin | Die Schildknappin beschützen | 60 s |
| Barbar | Drei Wellen besiegen | 47 s |
| Zauberer | Drei Siegel der Reihe nach mit Zaubern treffen | 34 s |
| Nekromant | Die Echos besiegter Schatten beim Obelisken binden | 45 s |
| Waldläufer | Fünf bewegliche Ziele aus mindestens 78 Pixeln Distanz mit Pfeilen treffen | 38 s |
| Schurke | Das Siegel holen und unentdeckt den Ausgang erreichen | 45 s |
| Mönch | An drei Idolen ausweichen und direkt danach im Nahkampf treffen | 40 s |
| Druide | Drei Heilringe entzünden und den Wurzelgeist am Leben halten | 32 s |
| Barde | Fünf Töne zur richtigen Zeit auf den Feldern spielen | 35 s |

### Die Bardenreihe

Bis zum Beginn der Reihe steht im Klassenbaum nur **???**. Greta erzählt in der Goldenen Laterne von der verschollenen Laute. Finde sie auf Turmebene 2 und bring sie zurück. Für die Reparatur brauchst du **2 Holz und 1 Waldkraut**. Danach spielst du drei passende Phrasen am Tavernenabend oder bei einem laufenden Fest. Erst damit wird der Barde als dritter Aufstiegsweg freigeschaltet. Stufe und Rang gelten weiterhin.

### Volk und Herkunft

Volk, Herkunft und Klasse sind unabhängig. Jede Kombination ist möglich. Die Volksboni fallen klein aus; Kampfrolle, Waffen und Skills bestimmt weiterhin die Klasse. Die Herkunft gibt ihren bisherigen Bonus zusätzlich.

| Volk | Wertebonus | Eigenschaft | Volksfähigkeit · R |
| --- | --- | --- | --- |
| Mensch | +2 auf alle Stats | Anpassungsfähig: +10 % EXP | **Zweiter Atem** heilt 25 % der maximalen LP, einmal pro Ebene und Aufstieg. Abklingzeit 32 s. |
| Elf | +4 Geschick, +3 Intelligenz | Waldgespür: Ungeöffnete Truhen und geheime Durchgänge in 175 Pixeln Umkreis auf der Minimap | **Sternenschritt** springt bis zu 76 Pixel in Blickrichtung durch Gegner. Wände stoppen ihn. Abklingzeit 18 s. |
| Zwerg | +4 Stärke, +3 Verteidigung | Steinhaut: −10 % erlittener Schaden und +5 Prozentpunkte Schmiedeerfolg, höchstens 100 % | **Ahnengroll** stößt Gegner im Umkreis von 55 Pixeln bis zu 28 Pixel zurück und betäubt sie 1,1 s. Bosse sind kürzer betäubt. Abklingzeit 22 s. |

Die Hotbar zeigt, wann die Volksfähigkeit bereit ist. Waldgespür verrät nur den Ort. Es öffnet weder Truhen noch geheime Wege.

Menschen sammeln sich in den Städten am Turmfuß. Elfen aus dem Flüsterwald folgen alten Pfaden hinauf. Zwerge aus den Basaltstollen suchen nach den Wurzeln des Turms. Jora ist Zwerg, Elva ist Elfe. Auch andere Figuren erzählen je nach Volk des Spielers etwas anderes.

**Fortschritt**

- Level-Up: Stats steigen nach Klassen-Daten, dazu 1 Skillpunkt
- Du lernst Skills im Baum und weist sie den Hotbar-Plätzen 1 bis 4 zu. Der Basisangriff bleibt erhalten.
- Gildenrang F, E, D und so weiter steigt durch Aufträge und schaltet höhere Ebenen frei

### Klassenschulen und Skillbaum

Der Weg vom Turmplatz zum Trainingsgelände führt durch das Akademieviertel. Alle vier Schulen sind für jede Klasse frei zugänglich. Die Minimap und der Weltatlas zeigen jede Schule. Du kannst innerhalb einer Schule frei zwischen den Bereichen laufen.

| Schule | Klasse | Vor dem Gebäude | Innen |
| --- | --- | --- | --- |
| Kampfschule | Krieger | Steinbau mit Wappen und Strohpuppen | Waffenhalle, Arena, Paladin- und Barbarenflügel |
| Magierturm | Magier | Sternwarte und schwebende Kristalle | Bibliothek, Experimentierraum, Zauberer- und Nekromantenbereiche |
| Jägerhütte | Jäger | Holzbau am Waldrand und Schießstand | Trophäen, Werkbank, Waldläufer- und Schurkenbereiche |
| Tempel des Lichts | Kleriker | Heller Glockenturm und Garten | Andachtsraum, Heilgarten, Bereiche für Mönch und Druide |

Sprich mit der Schulleitung für Unterricht, Training und Aufträge. Die Aufstiegsmentoren betreuen die Prüfungen. Die Lehrkräfte haben Tagesabläufe, Geburtstage und Freundschaften.

| Stufe des Baums | Voraussetzung | Kosten |
| --- | --- | --- |
| 1 | Klassenwahl | Kostenlos |
| 2 | Unterricht ab Charakterstufe 5 | 24 G + 1 Schleimgel |
| 3 | Unterricht ab Charakterstufe 10 | 54 G + 1 Leuchtspore |
| 4 | Unterricht nach dem Aufstieg | 96 G + 1 Irrlichtstaub |

Für Rang 3 und höher braucht ein aktiver Skill eine Trainingseinheit. Am nächsten Spielmorgen ist sie fertig. Nur die eigene Schule verteilt investierte Skillpunkte neu. Es gibt pro Schule ein bis zwei wechselnde Aufträge. Jeder erfüllte Auftrag bringt einen Skillpunkt. Der Schulladen verkauft Schulkleidung und Bücher für Skill-Varianten.

| Angebot | Kosten | Voraussetzung |
| --- | ---: | --- |
| Training für Rang 3, 4 oder 5 | 32 / 58 / 92 G | Der vorige Rang ist gelernt. Nur ein Training gleichzeitig. |
| Punkte neu verteilen | 24 G + 6 G pro Charakterstufe | Eigene Schule. Unterricht und erlernte Fremdfähigkeit bleiben. |
| Fremdlehre | 88 G | Ab Stufe 20. Genau eine Fähigkeit aus einer anderen Schule. |
| Schulkappe / Schulmantel | 42 / 72 G | In allen Schulen erhältlich. |
| Buch für eine Skill-Variante | 78–88 G | Eigene Schule, ab Stufe 10 mit Unterricht für Baumstufe 3. |

Fremdlehre ändert weder deine Klasse noch deinen Aufstieg. Du kannst zum Beispiel als Krieger im Tempel Heilung lernen.

| Knoten | Wirkung |
| --- | --- |
| Aktiv | Rang 1 bis 5. Pro zusätzlichem Rang steigt der Grund-Schadensfaktor um 11,5 % und die Grund-Abklingzeit sinkt um 4,5 %. Heilung, Schutz und Dauer verbessern sich je nach Skill. |
| Passiv | Stärkt Werte oder eine bestimmte Fähigkeit. |
| Schlüssel | Verändert einmal pro Ast eine Fähigkeit deutlich. Frostprisma schickt 3 Geschosse mit je 64 % des Einzelgeschoss-Schadens. |

Jede Basisklasse hat zwei Äste und vier Baumreihen. Ein Aufstieg ergänzt einen dritten Ast. Jeder gekaufte Knoten oder Rang kostet einen Skillpunkt. Neue Knoten brauchen ihren Vorgänger und die passende Baumstufe. Du erhältst einen Skillpunkt pro Level-Up und weitere für Schulaufträge und ausgewählte Erfolge.

Mit **K** öffnest du den Skillbaum. Wähle einen Knoten, um den aktuellen und nächsten Rang zu vergleichen. Änderungen zählen erst nach dem Bestätigen. Ziehe erlernte Skills auf die Hotbar oder weise ihnen einen Platz im Baumfenster zu. Alte Spielstände behalten ihre bereits verfügbaren Skills und erhalten investierte Talentpunkte zurück.

## Kampf

Der Kampf ist Echtzeit und soll sich knackig anfühlen: Jeder Treffer gibt klares Feedback, jeder Gegnerangriff ist vorher erkennbar.

**Steuerung**

| Aktion | Taste |
| --- | --- |
| Bewegen | WASD |
| Angriff | Linksklick oder J, Fernkampf zielt zur Maus |
| Ausweichrolle | Leertaste oder Shift, Unverwundbarkeit, Cooldown ca. 0,8 s |
| Skills | 1 bis 4 |
| Tränke | Q und V |
| Volksfähigkeit | R |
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

Der Kleriker kann ab Ebene 3 Teile der **Morgenwacht** finden. Zwei Teile geben 9 LP. Drei Teile geben zusätzlich 10 MP und 2 Verteidigung. Vier Teile heilen pro Treffer 1,5 % der maximalen LP.

Gold kauft Grundbedarf, aber echter Fortschritt braucht Material und Essenzen aus dem Turm. Das verbindet Stadt und Turm.

### Ausrüstung und Seltenheit

Ein Basis-Item bekommt beim Fund sein Item-Level. Das entspricht der Ebene. Werte steigen mit dem Item-Level und der Seltenheit. Zusätze erscheinen als Präfix oder Suffix. Aufwertungen reichen von **+0 bis +10**.

| Seltenheit | Farbe | Eigenschaften | Ab Ebene | Darstellung beim Drop |
| --- | --- | --- | ---: | --- |
| Gewöhnlich | Weiß | Keine | 1 | Farbiger Umriss |
| Ungewöhnlich | Grün | 1 Bonus | 1 | Farbiger Umriss |
| Selten | Blau | 1–2 Boni | 1 | Farbiger Umriss |
| Episch | Lila | 2–3 Boni | 3 | Leuchten |
| Legendär | Orange | 3–4 Boni | 5 | Lichtsäule, Klang und kurzer Zeitlupenmoment |
| Mythisch | Rot und Türkis | 4 Boni + mythischer Effekt | 10 | Lichtsäule, kurzer Lichtblitz und Fanfare |
| Göttlich | Gold mit weißem Schimmer | 4 Boni + Segen | 20 | Lichtsäule, kurzer Lichtblitz und Fanfare |
| Dämonisch | Pulsierendes Schwarz-Rot | 5 Boni + Fluch | 20 | Lichtsäule, kurzer Lichtblitz und Fanfare |

- Göttlich und Dämonisch sind gleichrangig. Ein Gegenstand kann nicht beides sein.
- Mythische Effekte wirken beispielsweise bei Treffern, beim Ausweichen oder beim Besiegen eines Gegners. Ein göttlicher Segen hat keinen Nachteil.
- Dämonische Teile kommen unidentifiziert in die Tasche. Der Alchemist enthüllt Werte und Fluch. Ein angelegtes Teil bleibt gebunden, bis der Alchemist es mit Gold und Material reinigt.
- Beim Einsammeln steigt der Name in der Seltenheitsfarbe auf. Der Tooltip zeigt Item-Level, Eigenschaften, Set-Boni und besondere Effekte. **Weniger Bewegung** unterdrückt den Lichtblitz.
- Es gibt einen einzigartigen Fund pro Boss der Ebenen 1–10. Feste Werte, ein eigener Effekt und ein kurzer Flavortext unterscheiden ihn von gewöhnlicher Beute. Die Schleimkrone verlangsamt beim Ausweichen Gegner in der Nähe.
- Jede Klasse hat ein vierteiliges Set. Bei **2, 3 und 4** gleichzeitig angelegten Teilen kommen weitere Boni hinzu.
- **Tasche → Sammlung** merkt sich einzigartige Funde und Set-Teile, auch nachdem du sie verkauft oder zerlegt hast. Unbekannte Funde sind Silhouetten. Im Sammlungs-Hub siehst du die entdeckten Bereiche und ihren Fortschritt.
- Der Turm ist bis Ebene 10 spielbar. Mythische Beute ist ab Ebene 10 möglich. Göttliche und dämonische Beute bleibt vorerst Dev-Tests vorbehalten.

### Turmtruhen

| Truhe | Fundort | Beute und Zugang |
| --- | --- | --- |
| Holzkiste | Normale Räume | Gold, Tränke, Material, gelegentlich Ausrüstung bis Selten. Kein Schlüssel. |
| Eisentruhe | Seltener in Räumen oder in Geheimräumen | 1–2 Ausrüstungsteile. Ab Ebene 3 Chance auf Episch. Kein Schlüssel. |
| Goldtruhe | Nach jedem Boss | 2–3 Ausrüstungsteile. Mindestens Selten auf Ebene 1–2, mindestens Episch ab Ebene 3. Chance auf einen einzigartigen Fund. |
| Verschlossene Truhe | Geheimräume und schwere Räume | Wie Goldtruhe. Ab Ebene 5 höhere Chance auf Legendär. Braucht einen Turmschlüssel. |
| Mythische Truhe | Sehr selten ab Ebene 10 | Mindestens ein legendäres Teil. Chance auf Mythisch. Braucht einen mythischen Schlüssel. |
| Mimic | Als Eisen- oder Goldtruhe getarnt | Zähne oder Zunge verraten ihn. Erst im Kampf besiegen, dann gibt es Beute wie aus einer Goldtruhe. |

- Lass dich vom Deckel nicht ablenken: Die Beute fliegt heraus und landet auf dem Boden. Goldtruhen leuchten beim Öffnen.
- Turmschlüssel sind seltene Drops und Auftragsbelohnungen. **Fünf mythische Fragmente** ergeben beim Alchemisten einen mythischen Schlüssel.
- Ab Ebene **5** zählt jede normale Goldtruhe ohne legendären Fund für die Glückshilfe. Die Chance steigt bei weiteren Fehlschlägen; spätestens die **8.** berechtigte Truhe enthält Legendär oder höher. Ein Treffer setzt den Zähler zurück.

| Beispiel aus der Spielbalance | Chance |
| --- | ---: |
| Grundwurf auf Ebene 5: Gewöhnlich / Ungewöhnlich / Selten | 35 % / 36 % / 22,5 % |
| Grundwurf auf Ebene 5: Episch / Legendär | 5,7 % / 0,8 % |
| Eisentruhe auf Ebene 3, pro Teil: Episch | 10 % |
| Goldtruhe auf Ebene 5, pro Teil: Legendär vor Glückshilfe | 6 % |
| Goldtruhe eines Bosses, pro Truhe: zugehöriges Unikat | 4 % |
| Glückshilfe pro verpasster Goldtruhe | +2 Prozentpunkte |
| Verschlossene Truhe auf Ebene 5, pro Teil: Legendär | 14 % |
| Mythische Truhe auf Ebene 10, nach dem garantierten Teil: Mythisch | 22 % je weiterem Teil |

### Zerlegen und Umschmieden

- Die Schmiede zerlegt ein nicht angelegtes Inventarteil in Essenzen seiner Seltenheit. Angelegte oder favorisierte Gegenstände sind geschützt.
- Beim Umschmieden wählst du einen Bonus. Nur dieser Bonus wird für Essenzen neu gewürfelt.
- Einzigartige, göttliche und dämonische Ausrüstung ist vom Umschmieden ausgeschlossen.

| Alchemist, Beispiel Item-Level 20 | Kosten |
| --- | --- |
| Identifizieren | 16 G und 2 Himmelsessenzen |
| Fluchreinigung | 29 G, 2 Sonnenessenzen und 1 Mythenessenz |

**Läden**

| Ort | Funktion |
| --- | --- |
| Ausrüstungsladen | Kaufen und verkaufen, Angebot skaliert mit höchster Ebene |
| Schmiede | Upgrades, Zerlegen und Umschmieden. Bei Upgrades sinkt die Erfolgschance ab +5. |
| Alchemist | Tränke und Rückkehrrolle, Identifizierung und Fluchreinigung, mythische Schlüssel |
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
2. Volk → Aussehen → Herkunft → Name. Die drei Volkskarten zeigen Figur, Boni, Eigenschaft, Fähigkeit und einen kurzen Lore-Satz. Die animierte Vorschau lässt sich in vier Richtungen drehen.
3. Auf der Straße vor dem Stadttor erscheint der Hinweis „Melde dich bei der Gilde im Turm an.“ Die Straße und der Marker führen zur Gilde.
4. Bei Mira melden und eine Klasse wählen. Danach erhältst du den Hofschlüssel. Er öffnet nur das Hofhaus. Den Hof selbst kannst du vorher erkunden.
5. „Dein neues Zuhause“ führt zum Hof im Osten. Der Auftrag endet beim Betreten des Hofhauses.

**Optionen beim Gestalten**

| Option | Auswahl |
| --- | --- |
| Name | Freitext, max. 12 Zeichen |
| Körper | Menschen und Elfen: Standard. Zwerge: kompakt, kürzer und breiter. |
| Haut und Haare | Menschen: volle Grundpalette. Elfen: hellere, kühlere Haut, spitze Ohren und zusätzlich Silber, Hellblond und Waldgrün. Zwerge: kräftige Rot-, Kupfer- und Grautöne. |
| Frisur | 8 Varianten |
| Bart | Zwerge: 6 Varianten, darunter geflochtene Bärte. Glattrasiert bleibt möglich. |
| Augenfarbe | 5 Farben |
| Kleidungsfarbe Startoutfit | 4 Farben |
| Herkunft | Bauernkind (+5 HP), Bücherwurm (+5 MP), Straßenkind (+3 % Tempo) |

Der Zufalls-Button bleibt. Ein anderes Volk übernimmt alle passenden Merkmale und setzt nur unpassende zurück. Beide Körper verwenden 16 × 32 Pixel pro Frame. Helm, Körperrüstung und Waffen sitzen am Kopf, Körper oder an der Hand passend zur Figur. Fehlt eine besondere Ausrüstungsschicht, sitzt die Standardschicht am passenden Anker. Vorschau und Spiel zeigen dieselbe Figur. Alte Spielstände übernehmen ihr Aussehen als Mensch.

**Klassenwahl bei Mira**

- Vier Klassenkarten: animierte Vorschau der eigenen Figur mit Startausrüstung, Stat-Balken, Start-Skills, ein Satz zum Spielstil
- Bestätigung mit kurzer Zeremonie (Licht-Effekt, Rang F wird vergeben)
- Klassenwechsel bis Stufe 5 kostenlos bei Mira, danach nicht mehr

## Onboarding

Ein neues Spiel beginnt mit wenigen Menüs. Die anderen erscheinen nach und nach. Bestehende Spielstände behalten ihre bereits verfügbaren Funktionen.

| Spieltag | Was dazukommt |
| --- | --- |
| 1 | Laufen, Gildenempfang, Klassenwahl, Kampf auf Ebene 1, Inventar und Hofschlüssel |
| 2 | Schmiede, Alchemist, Gildenbrett und Skillbaum; Karte und Figurenfenster |
| 3 | Werkzeuge und erste Saat per Brief; Feld räumen und bepflanzen |
| 4 | Schreinerei öffnen und eine Hausreparatur in Auftrag geben |
| 5 | Fischer Hanno, Angel und Fischbuch |
| 6 | Kalender, Geburtstage, Freundschaft und Geschenke; Gretas Tipp per Brief |
| 7 | Erster Wochenmarkt und Kochen, sobald Runa die Küche fertig ausgebaut hat |

Wer Ebene 2 erreicht, kommt früher an die ersten Hofaufgaben. Wer bereits Ebene 3 erreicht, bekommt auch die restlichen Freischaltungen in derselben Reihenfolge. Hausausbau, Shopzeiten und andere Voraussetzungen bleiben bestehen. Der erste Wochenmarkt findet für neue Spieler am **siebten Tag** statt. Danach gilt wieder der reguläre Samstag.

### Hinweise, Post und Tagesziele

- Beim ersten Kontakt erklärt eine kleine Box höchstens zwei kurze Hinweise. Außer dem ersten Weg zur Gilde und dem ersten Kampf ist nichts davon Pflicht.
- Unter **Pause → Tutorial-Hinweise** kannst du die Boxen abschalten. Bereits kennengelernte Erklärungen stehen jederzeit in **Hilfe**.
- Im Hofbriefkasten liegen Briefe von Mira, Runa, Hanno oder Greta. Manche kommen morgens, andere nach einem Fortschritt, bei Freundschaft oder rund um ein Fest. Beilagen gibt es nur einmal. Ist die Tasche voll, kannst du sie später abholen.
- Unter der Quest steht ein kleines Tagesziel. Es wechselt oder verschwindet, sobald du die passende Aktion erledigst. Unerledigte Aufgaben sind kein Grund, den nächsten Tag zu blockieren.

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
| Turm Ebene 3 bis 10 | Dungeon | dunkler, mehr Spannung |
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

Die Stadt verändert sich sichtbar über den Tag. Die Spieluhr und das Kalenderdatum stehen beim Gold.

| Regel | Wert |
| --- | --- |
| Ein Spieltag | 20 Minuten aktive Spielzeit, von 06:00 bis 02:00 Uhr |
| Schlafen | Bett im Hofhaus. Es ist danach 06:00 Uhr. |
| Um 02:00 Uhr im Freien | Du wachst im Hofhaus auf, vor der Schlüsselübergabe in der Gildenhalle. Du verlierst 5 % deines Goldes (mindestens 1 G, wenn du Gold hast). |
| Um 02:00 Uhr drinnen | Ein neuer Tag beginnt ohne Goldverlust. |

- In Stadt, Wald, Trainingsgebiet und sicheren Innenräumen läuft die Uhr. In Turmkammern und am Checkpoint pausiert sie.
- Spielmenüs halten die Zeit an. Schlafen speichert und füllt LP und MP auf.
- Die Woche hat sieben Tage. Das Datum steht neben der Uhr.

**Stadtlicht und Stadtgärten im Playtest**

| Ort | Blumen und Laternen |
| --- | --- |
| Turmplatz | Helle Steinbeete mit Rosen und Lavendel. Hohe Bronzelaternen am Platz und am Gildeneingang. |
| Markt | Terrakottagefäße, kräftige Blüten und dunkle Eisenlaternen. |
| Wohnviertel und Lindenpark | Holzbeete, lockere Wildblumen und niedrigere Gartenlaternen. |

- **Umschalt+L** oder **Pause → Lichtstimmung** wechselt zwischen **Automatisch**, **Tageslicht** und **Abendblau**. Die Auswahl bleibt gespeichert.
- Im Abendblau zeichnen Laternen warme Lichtflecken auf den Weg. Fenster und Kamin leuchten. Der Brunnen und der Teich spiegeln Licht.
- Figuren, Wege und Piktogramme bleiben lesbar. Die Option **Weniger Bewegung** beruhigt flackerndes Licht.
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
- Bei Regen und Gewitter suchen manche Bewohner Zuflucht. Die Taverne ist dann voller.

## NPCs und Beziehungen

Die Stadtfiguren und zwölf Lehrkräfte im Akademieviertel haben eigene Freundschaften. Im Figurenfenster findest du ihre Porträts, Herzen und entdeckten Lieblingsgeschenke.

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
- Gespräche reagieren auf Tageszeit, Wochentag, Herzen, erreichte Ebene und aktive Aufträge. Die Lehrkräfte haben eigene Tagesabläufe und Geburtstage, ebenso wie die wichtigen Stadtfiguren.

## Jahreszeiten, Kalender und Feste

Das Spiel beginnt an **Frühling 1, Jahr 1**. Jede Jahreszeit dauert **28 Tage**, von Montag bis Sonntag in vier Wochen. Auf Winter 28 folgt Frühling 1 im nächsten Jahr.

| Jahreszeit | So verändert sich die Welt draußen |
| --- | --- |
| Frühling | Frisches Grün, Blüten an Bäumen und in den Beeten. |
| Sommer | Sattes Grün und längere helle Abende. |
| Herbst | Orange und rote Kronen, Laub auf Wegen und Kürbisse. |
| Winter | Kahle Bäume, Schnee auf Wegen und Dächern, sichtbarer Atem und frühe Dunkelheit. |

- Turmkammern und Innenräume haben keine saisonale Beleuchtung. Feste können den Turmsockel vorübergehend schmücken.
- Draußen ist Musik je Jahreszeit zugeordnet. Festmusik erklingt am Veranstaltungsort.

| Draußen wird es dunkel | Uhrzeit |
| --- | --- |
| Frühling | 20:00 |
| Sommer | 21:30 |
| Herbst | 19:30 |
| Winter | 17:30 |

- Der Kalender hängt am Turmplatz und im Hofhaus. **L** und **Pause → Kalender** öffnen ihn unterwegs.
- Pfeile blättern zwischen Jahreszeiten und Jahren. Der aktuelle Tag ist markiert. Jeder Eintrag zeigt Ort, Zeit und Beschreibung.
- Samstagsmarkt, Feste und Gilden-Events stehen von Anfang an im Kalender. Geburtstage kommen nach dem Kennenlernen hinzu.
- Am Morgen vor und am Morgen eines Termins erscheint ein Hinweis. Ein verpasstes Fest kehrt im nächsten Jahr zurück.
- Ältere Spielstände beginnen im neuen Kalender an Frühling 1. Figurenfortschritt und Besitz bleiben erhalten.

| Geburtstag | Datum | Geburtstag | Datum |
| --- | --- | --- | --- |
| Mira | Frühling 7 | Pip | Frühling 22 |
| Elva | Sommer 9 | Jora | Herbst 6 |
| Greta | Herbst 23 | Benno | Winter 12 |

Ein Geschenk am Geburtstag verändert die Freundschaft **achtfach**. Die normale Obergrenze von zehn Herzen bleibt bestehen. Geburtstage fallen nicht auf Festtage.

### Die sechs Feste

Während eines Fests schließen Läden und Turmtor. Am Festort sind die sechs Hauptfiguren und ein Händler mit Sonderwaren. Eine kurze Szene schließt das Fest ab. Danach geht es zurück zum Hof. Ohne Schlüssel bleibt das Hofhaus verschlossen.

| Datum | Fest | Zeit | Ort und Aktivität |
| --- | --- | --- | --- |
| Frühling 13 | Blütenfest | 09:00–14:00 | Turmplatz. Saatgutmarkt und Blumentanz. Seltene Samen als Andenken. |
| Sommer 15 | Turmlauf der Gilde | 09:00–14:00 | Gildenhalle und Sonderebene. Laufe auf Zeit und miss dich mit der Rangliste der Gilde. |
| Sommer 28 | Laternennacht | 19:00–23:00 | See mit Steg. Lass eine Laterne über dem Wasser aufsteigen. |
| Herbst 16 | Erntefest | 09:00–14:00 | Turmplatz. Stelle Ernte oder Fundstücke aus dem Turm aus. Die Wertung bestimmt den Preis. |
| Herbst 27 | Geisternacht | 18:00–23:00 | Wald. Folge den Kürbislaternen durch das Labyrinth und finde den Schatz. |
| Winter 25 | Sternenfest | 09:00–14:00 | Gildenhalle. Ziehe einen Namen und tausche Wichtelgeschenke. |

Die Festsamen lassen sich auf dem Hof in ihrer passenden Jahreszeit aussäen.

### Gilden-Events

Das Gildenbrett und der Kalender zeigen die laufende Gildenwoche. Gegner auf der genannten Ebene lassen doppelt so viel Gold und Gegenstände fallen. Erfahrung und Truhen bleiben gleich.

| Jahreszeit | Tage | Ebene |
| --- | --- | ---: |
| Frühling | 19–23 | 3 |
| Sommer | 5–8 | 2 |
| Herbst | 8–12 | 4 |
| Winter | 17–23 | 5 |

## Wetter, Angeln und Kochen

### Wetter

Die Vorhersage für morgen steht auf dem Turmplatz und am Wetterfrosch-Glas auf dem Hof. Am nächsten Morgen tritt das angekündigte Wetter ein. Festtage bleiben trocken. Im Turm gibt es weder Regen noch Schnee.

| Saison | Sonnig | Bewölkt | Regen | Gewitter | Nebel | Schnee |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Frühling | 42 % | 27 % | 31 % | – | – | – |
| Sommer | 63 % | 19 % | 10 % | 8 % | – | – |
| Herbst | 31 % | 24 % | 22 % | – | 23 % | – |
| Winter | 34 % | 37 % | – | – | – | 29 % |

- Regen und Gewitter gießen auch Beete, die an diesem Tag neu angelegt werden. Eine Gießkanne ist nicht nötig.
- Bei Gewitter kann ein Blitz auf dem Hof einschlagen. Er versengt höchstens eine freie Stelle. Figuren und Pflanzen nehmen keinen Schaden. Runas Blitzableiter schützt den Boden.
- Draußen ändern sich Licht, Geräusche und Partikel. Im Winter fällt Schnee, im Herbst kann sich Nebel bilden.

| Blitzschutz | Wert |
| --- | ---: |
| Chance auf einen Hofblitz pro Gewittertag | 16 % |
| Versengte Stelle | 3 Tage |
| Blitzableiter bei Runa | 85 G |

### Angeln

Fische am Nebelweiher, am Hofbach, am Birkenbach im Wald oder an einer stillen Wasserstelle im Turm. Die Startangel gibt es bei Fischer Hanno am See; Feststände verkaufen ebenfalls Angelbedarf.

- Drücke **E** am Wasser. Halte die Auswurftaste für Kraft und lass los. Reagiere auf den Biss. Halte beim Einholen das Fischsymbol im Fangbalken.
- Köder sind optional. Sie beeinflussen, was oder wie schnell etwas anbeißt. Nicht jeder Fisch ist an jedem Gewässer verfügbar. Jahreszeit, Uhrzeit und Regen entscheiden mit.
- Unter **Inventar → Sammlung → Fischbuch** stehen gefangene Arten und ihre größten Längen. Unbekannte Arten bleiben verdeckt. Zwei Fische sind legendär.
- Die Wasserstellen im Turm sind nur nach dem Kampf benutzbar. Draußen können seltene Fische an Regen gebunden sein; im Turm ist das Wetter kein Fangfaktor.

| Angelbedarf oder Fang | Bedingung |
| --- | --- |
| Schilfrute | Kostenlos bei Hanno oder am Laternensteg |
| Birkenrute / Silberfadenrute | 180 G / 540 G |
| Wurm- / Leuchtköder | 6 G / 18 G pro Wurf |
| Regenaal | Sommer oder Herbst, 18:00–03:00, Regen oder Gewitter, See oder Birkenbach |
| Sturmsilber (legendär) | Sommer, 18:00–22:00, Gewitter am See |
| Sternenaal (legendär) | Wasserbecken auf Turmebene 10 |

### Kochen

Nach Runas Ausbau ist die Hofküche offen. Dort wählst du ein gelerntes Rezept. Die Zutaten kommen automatisch aus Tasche und gemeinsamem Lager. Fertige Gerichte kannst du mitnehmen und später essen.

- Rezepte lernst du über Freundschaft, kaufst sie in der Taverne oder findest sie im Turm.
- Gerichte verwenden Gemüse, Fisch oder Turm-Materialien. Sie geben unter anderem Feldenergie, LP oder einen zeitlichen Kampfbonus.
- Es wirkt höchstens **ein Essen und ein Getränk** gleichzeitig. Ein neues Essen ersetzt das alte; das Getränk bleibt. Das HUD zeigt beide Wirkzeiten. Kampfboni laufen im Turm auch dann ab, wenn dort die Tagesuhr steht.

| Beispielrezept | So lernst du es | Wirkung |
| --- | --- | --- |
| Hofpfanne | Von Anfang an | 25 Ausdauer, 6 Min. lang +5 % Lauftempo |
| Wachtbarschsuppe | Mira ab 2 Herzen | 20 Ausdauer, 10 Min. lang +10 % Schaden |
| Warmer Hofmost | Bei Greta für 44 G | Bis zu 34 MP und 29 Ausdauer, 7 Min. lang +6,5 % Angriffstempo |
| Kristallsaibling auf Kräuterbett | Rezeptfund auf Ebene 7 | Bis zu 75 LP und 46 MP, 24 Ausdauer, 8 Min. lang 12 % weniger erlittener Schaden |

Es gibt 12 neue Rezepte. Die bisherigen Mahlzeiten bleiben verfügbar.

## Erfolge und Statistiken

Im Figurenfenster findest du **Statistik**, **Rekorde** und **Erfolge**. Im ersten Spiel beginnen diese Menüs mit dem Figurenfenster. Spielereignisse werden einmal erfasst; Statistik und Erfolge nutzen denselben Fortschritt. Ableitbare Werte wie Stufe, Ebene, Herzen und Sammlung werden aus älteren Spielständen übernommen. Unbekannte alte Werte und Zeiten werden nicht erfunden.

| Statistik | Was gezählt wird |
| --- | --- |
| Allgemein | Spielzeit, Spieltage, Jahr, Schritte, verdientes und ausgegebenes Gold |
| Turm | Höchste Ebene, geschaffte Räume, Gegner pro Typ, Bosse, Tode, getrunkene Tränke |
| Kampf | Höchster Treffer, Krit-Quote, Ausweichrollen, längste Serie ohne erlittenen Treffer |
| Loot | Geöffnete Truhen nach Typ, gefundene Ausrüstung nach Seltenheit, Mimics |
| Hof | Ernte, Fische, gekochte Portionen, fertige Reparaturen |
| Gemeinschaft | Geschenke, Herz-Szenen, besuchte Feste |

**Rekorde.** Eine Ebenenzeit beginnt beim normalen Betreten der Ebene und endet beim Bosssieg. Die Bosszeit beginnt separat in der Bosskammer. Im Turm zeigt eine kleine Stoppuhr die aktuelle Zeit und die Bestzeit. Grün bedeutet unter der Bestzeit, rot darüber. Menüs und Dialoge zählen nicht zur Laufzeit. Größte Fische, Höchsttreffer, Trefferfreie Serien und der beste Turmlauf-Rang stehen ebenfalls in den Rekorden.

**Erfolge.** Es gibt rund fünfzig Start-Erfolge in acht Kategorien. Einige wachsen durch Bronze, Silber und Gold. Geheime Erfolge zeigen „???“ mit einem kleinen Hinweis. Eine Nachricht mit Symbol und Ton folgt erst, wenn kein Dialog oder Bosskampf mehr läuft. Beim ersten Laden eines alten Spielstands erscheint höchstens eine Sammelmeldung. Titel, Hut, Umhang und Wappen sind kosmetisch; manche Erfolge geben etwas Gold. Ausgewählte Meilensteine geben einen Skillpunkt. Du wählst Titel und Kleidung im Profil. Kosmetik verändert keine Kampfwerte.

| Kämpfer-Erfolg | Besiegte Gegner |
| --- | ---: |
| Bronze | 100 |
| Silber | 1.000 |
| Gold | 10.000 |

**Sammlung.** Unter **Inventar → Sammlung** findest du Unikate und Sets, Fischbuch, Rezepte, Pflanzen samt Turmsamen und das Bestiarium. Jeder Bereich zeigt seinen Fortschritt. Wer einen Bereich abschließt, bekommt einen eigenen Erfolg.

| Bestiarium | Was du siehst |
| --- | --- |
| 0 Siege | Unbekannte Silhouette |
| 1 Sieg | Bild, Name und Anzahl |
| 10 Siege | Schwäche und Verhalten |
| 50 Siege | Ausführlicherer Eintrag |

## UI, HUD und Design System

Die gesamte Oberfläche ist ein Pixel-Overlay im Spiel, nicht HTML um das Spielfeld herum. Es gibt nur eine Schriftfamilie (Pixel- oder Bitmap-Font).

**HUD**

- Oben links: Name und Stufe, HP, MP, EXP, darunter Ort und aktive Quest
- Oben rechts: Gold, Uhrzeit, Jahreszeit, Tag und Wochentag
- Unten mittig: Hotbar mit Skills 1 bis 4, Tränken (Q und V) und Volksfähigkeit (R). Abklingzeiten sind sichtbar.
- Unten rechts: Minimap mit Gebietsname, Spielerpfeil, Gebäude-Icons, Ausgängen und Questziel. Wähle ein Symbol oder öffne „Orte“, um die Namen in der Umgebung zu sehen.
- Alle Elemente mit gleichem Randabstand, nichts wird am Bildrand abgeschnitten

**Orientierung in der Welt**

- Nahe einer Ladentür erscheint direkt darüber der Name mit **E**, etwa „Schmiede · E“. Der kurze Hinweis nutzt dieselbe Pixelschrift wie das HUD und blendet beim Weggehen aus.
- Beim Betreten eines Viertels oder Gebiets zeigt das Ortsbanner kurz den Namen. Danach steht der Ort wieder im HUD.
- Die Minimap markiert Wege in Nachbargebiete. Der Weltatlas zeigt die Namen und Symbole der entdeckten Gebäude; unerforschte Bereiche bleiben verdeckt.

**Fenster und Tasten**

| Taste | Fenster |
| --- | --- |
| I | Tasche mit Gegenstands-Tabs und Sortierung |
| C | Profil: Ausrüstung, Skillbaum, Klasse, Volk und Herkunft, Beziehungen, Erfolge, Statistik und Rekorde |
| K | Profil direkt im Skillbaum öffnen |
| J | Aufträge |
| M | Weltkarte mit Fog of War |
| N | Minimap ein/aus |
| Esc | Pause, Optionen |
| L | Kalender |
| Umschalt+L | Tageslicht und Abendblau umschalten |
| F1 | UI-Galerie (Entwicklung) |
| F2 | Debug-Menü (Entwicklung) |

**Komponenten:** Panel (9-Slice), Button mit Zuständen, Inventar-Slot mit Seltenheitsrahmen, Tooltip mit Stat-Vergleich, Dialogbox mit Namensschild und Tippeffekt, Leisten für HP, MP, EXP und Boss-HP, Toast-Meldungen, Fenster mit Tabs. Alle Farben, Abstände und Rahmen kommen aus Design-Tokens.

## Art- und Asset-Spezifikation

Alle Grafiken folgen einem festen 16px-Grid, damit Platzhalter und eigene Assets aus Aseprite 1:1 austauschbar sind.

**Atelier-Update**

Der Turmplatz hat einen gestuften Brunnen, Bronze am Gildentor und eine Glasrosette. Die Schulen haben eigene Glasfarben, Bodenmuster und Lichtakzente. Wald, See und Hof erhalten zusätzliche Pflanzen, Steine und Uferdetails. Im Turm unterscheiden sich Steinfriese und Lichtakzente nach Gebiet.

Figuren, Gegner- und Deko-Sprites behalten ihre Posen und Silhouetten. Feinere Schatten und Lichtkanten machen sie klarer lesbar. Tränke, Münzen, Ausrüstung und andere Item-Icons haben klarere Formen. HUD und Fenster tragen denselben warmen Rahmen. Wegführung, Trefferanzeigen und Spielregeln bleiben unverändert.

**Räume aus Stein und Holz**

Dungeon und Innenräume haben eigene Randprofile, Bodenschatten und Lichtquellen. Dekor schmückt Wände und Raumränder oder bereits vorhandene Möbel. Es sperrt keine Wege. Risse, Schreine und leuchtende Warnzeichen bleiben von reinem Schmuck unterscheidbar.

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
- **Spielstand:** localStorage mit Versionsnummer: Gebiet, Position, Inventar, Fortschritt, erkundete Bereiche, Beziehungen, Volk, Aussehen, Uhrzeit, Kalenderdatum und abgeschlossene Feste
- **Debug-Menü (F2):** Schnelle Testaktionen bleiben verfügbar.
- **Entwickler-Konsole (DEV / ^ / Backtick):** Öffnet per Klick auf **DEV** am linken Rand oder per Tastatur. Das Spiel pausiert. Befehle laufen per **Enter** oder **Ausführen**. Pfeiltasten holen frühere Befehle zurück. Tab ergänzt Befehle und IDs.
- **Dev-Spielstände:** Speichern und Laden in eigenen Test-Slots. Ein Reset braucht eine Bestätigung. Der öffentliche Build ignoriert den URL-Schalter und enthält keine Konsole.
- **Testszenarien:** Frischer Start, Mira, Treppe zu Ebene 5, Hof, reparierter Testhof, Nachtstadt, Endgame, Völkervergleich, Aufstieg, Unterricht am Magierturm und jedes der sechs Feste. [Befehlsübersicht und Startanleitung](dev-console.md).
- **Doku für Codex:** AGENTS.md (Architektur, Konventionen, Start), /docs/game-design.md (dieses Dokument), /docs/assets.md

## Roadmap und offene Fragen

Phase 1 bis 8 sind im HTML-Playtest umgesetzt. Inventar und Stadtgärten sind ebenfalls fertig. Neuer Einstieg, eigener Hof und die offene Gildenhalle ersetzen die frühere Fassung. Jahreszeiten, Kalender und Feste gehören zum neuen HTML-Build.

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

| Entwickler-Konsole | Hilfe, Verlauf, ID-Vervollständigung, Test-Slots und Szenarien | Fertig |
| Jahreszeiten und Feste | Vier Jahreszeiten, Kalender, Geburtstage, sechs Feste und vier Gildenwochen | Fertig |
| Item-System und Truhen | Acht Seltenheiten, Truhen und Mimics, Sammlung und erweiterte Werkstätten | Fertig |
| Völker | Mensch, Elf und Zwerg, Charaktererstellung, Volksfähigkeiten und NPC-Reaktionen | Fertig |
| Klassenaufstieg | Vier Basisklassen, neun Aufstiege, Prüfungen und Bardenreihe | Fertig |
| Hof und Gärtnern | Schreinerei, sechs Reparaturen, Möbel, saisonale Ernte, Turmsamen und Versand | Fertig |
| Stadt und Wegweiser | Kleine Piktogramme und Türhinweise, keine dauerhaft sichtbaren Textschilder | Fertig |
| Zweite Turmstrecke | Ebenen 6 bis 10, fünf Bosse, Windmarkt, neue Aufträge und Beute | Fertig |
| Wetter, Angeln und Kochen | Vorhersage, Regen und Blitzschutz, Fischbuch und Hofküche | Fertig |
| Onboarding | Sieben Tage, Erstkontakt-Hinweise, Hofpost und Tagesziele | Fertig |
| Erfolge und Statistik | Rekorde, kosmetische Belohnungen und Sammlungs-Hub | Fertig |
| Klassenschulen | Akademieviertel, Unterricht, Training, Aufstiegsprüfungen, Fremdlehre und Skillbaum im Profil | Fertig |
| Atelier-Update | Weltgrafik, Schul- und Turmdeko, Sprites, Item-Icons und UI-Rahmen | Fertig |
| Räume aus Stein und Holz | Eigenes Raumdesign für die Ebenen 1–10, das Hofhaus und die Läden | Fertig |

**Später:** Ebenen ab 11 und weitere Checkpoints, Spezialisierungen, südliche Felder, Begleiter im Turm, eigene Assets für alle Platzhalter.

**Offene Fragen**

- [ ] Spezialisierungen für Krieger und Jäger festlegen
- [ ] Gibt es Romanzen bei NPCs oder nur Freundschaft?
- [ ] Kann Pip als Begleiter in den Turm mitkommen?
- [ ] Story: Warum gibt es den Turm, und was wartet auf Ebene 100?
- [ ] Zielplattform langfristig nur Browser oder auch Desktop (z. B. mit Electron oder Tauri)?
