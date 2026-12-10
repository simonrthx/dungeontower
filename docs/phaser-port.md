# Phase 2b ins Phaser-Original übertragen

1. Aktuellen Stand und `docs/assets.md` im Original lesen. Keinen vorhandenen Entry Point oder Save überschreiben. Gildeneingang als Warp im breiten Turmsockel platzieren, nicht als getrenntes Gebäude.
2. Tabellen aus `phase2-data.js` ins bestehende Map-Format übertragen; Warp-IDs und Nachbar-Spawns aus dem Original übernehmen. `lockInCombat` blockiert die Auslösung (nicht nur das Bild). Räume und Versuchs-Save über IDs erhalten. Boss-Portal und gesperrte Treppe erst bei kompletter Kammerfreigabe zeigen.
3. `combat.js` als reinen Daten-/Rechenkern übernehmen und `game.js` als Zustandsreferenz nutzen. Phaser darf Sprite-Tweens und Effekte rendern, soll aber keine zweite Schadensberechnung oder zusätzliche Warp-Regeln einführen.
4. Die HUD-Interaktionen an die vorhandene Phaser-UI anbinden und die echte Sprite-Spezifikation vor dem Import prüfen. Placeholder-Sheets sind für diese Fassung, nicht automatisch ein Ersatz für Original-Art.
5. Alten Spielstand auf eine gültige Karte zurückführen; Klasse als wechselbares Trainingsset behandeln. Danach Produktionsbuild und Browserpfad für jede Klasse testen, insbesondere Türsperre, Split, Loot, Tod und Auftragsabgabe.
