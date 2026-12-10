# Technik der Platzhalter
Die referenzierte `/docs/assets.md` war im verfügbaren Cloud-Checkout nicht enthalten. Dieses Dokument beschreibt nur das vorläufige Austauschformat des Builds, nicht den Inhalt der fehlenden Datei.

- Pixelraster: Welt-Tiles 16 × 16, Figurenframes 16 × 32, transparente PNG ohne Glättung. Wie bei den bisherigen Figuren: vier Zeilen (unten, links, rechts, oben), je acht Spalten mit zwei Stand-, vier Lauf-/Hüpf- und zwei Aktionsframes. 128 × 128 je Sprite-Sheet. Fußanker: (8, 30) im Frame / origin (0.5, 0.9375).
- Sprites `phase_green`, `phase_blue`, `phase_red`, `phase_king`, `phase_mini` werden in `phase2-data.js` zugeordnet; der König wird aus dem gleichen Frame-Vertrag größer gerendert. Kollisionsradius und Zeichenpixel sind getrennt. Treffer-, Schatten- und Todesfeedback entstehen unabhängig vom Sprite.
- UI-/Hotbar-Icons: 16 × 16 transparente PNG; Dateiname ist die Schlüssel-ID. Bediensteter und Gildenhalle verwenden die bisherigen Pixel-Assets. Vorschaubilder sind für den Austausch der Sheets nicht erforderlich.
