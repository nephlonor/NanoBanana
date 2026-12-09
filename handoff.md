MODELL: opus
STATUS: DONE
PUSH: ja

# Ziel
Nano Banana 3 (GA 2026-12-08) ersetzt Nano Banana Pro; neue NB3-Funktionen in die App, Preise aktualisieren. NB3 als Standard (b63).

# Erledigt (b65)
- Rückmeldung zu b64: SVG im App-Bild und in Illustrator fast nur weiss. Laut Google-Notebook steckt der Bildinhalt als eingebettete Rasterebenen (`<image href="data:…">`, SVG-2-`href`) im SVG; Programme, die nur `xlink:href` lesen, lassen sie weg. Safari lässt sie beim Zeichnen auf ein Canvas weg (b64 hat jedes SVG so gezeichnet).
- `svgCompat()`: ergänzt `xmlns:xlink` und `xlink:href` neben jedem `href` (image/use/feImage/textPath), width/height aus der viewBox. Gilt für neue SVGs und beim Speichern älterer (`svgFileFrom`).
- Letzter SVG-Teil der Antwort statt des ersten (frühere können Entwürfe sein).
- Anzeige ohne Canvas: Slot und Viewer zeigen die SVG-Datei selbst im `<img>`. Druck, Vorschaubilder und PNG-Download nehmen Googles Vorschau (die flache Darstellung des SVG). Nur ohne Vorschau wird gezeichnet.
- Prompt: Zusatz "true vector artwork … do not embed raster images", damit echte Vektorgrafik kommt.
- Toast/Diag: Anzahl Formen, Texte, eingebettete Bilder.
- Playwright (gemockt): 40/40.
- Offen: nicht mit echtem Vertex/Illustrator geprüft. Wenn SVGs weiter leer sind: eine Datei aus der App anschauen (Zählung im Toast / `nb3-svg` im Diag).

# Erledigt (b64)
- Layered SVG zeigt das SVG selbst: `svgRender()` zeichnet die SVG-Datei (Grösse aus width/height, sonst viewBox; "100%" wird ersetzt) als PNG mit 2048 px langer Kante. Das Raster, das das Modell mitschickt (sah aus wie das Referenzbild), wird verworfen. Kann der Browser das SVG nicht auf ein Canvas zeichnen, wird die SVG-Datei direkt angezeigt.
- Viewer: Drucke mit SVG zeigen und speichern die SVG-Darstellung, auch ältere aus b62/b63 (deren gespeichertes Bild war noch die Vorschau). Vorschaubilder älterer Drucke und Verlaufseinträge bleiben die alte Vorschau.
- Playwright (gemockt): 36/36, prüft die Pixelfarbe des SVG statt der Vorschau.

# Erledigt (b63)
- NB3 ist Standard (`currentModel = "NB3"`, Knopf "NB 3" vorne, "Transparent" sofort sichtbar). 2.1 bleibt zweite Wahl und Fallback.
- Entwürfe tragen `modelDefaultV: 3`. Ein mit v2 gespeichertes 2.1 wird einmalig ignoriert (NB3 übernimmt); NB3/PRO aus v2 und alles aus v3 bleibt.
- Playwright (gemockt): 34/34, inkl. Neustart → NB3, v2-2.1 → NB3, v3-2.1 → 2.1.

# Erledigt (b62)
- `MODELS.NB3 = "gemini-nano-banana-3"` statt `PRO`, Knopf "NB 3". NB3 läuft fest auf `locations/global` (`MODEL_LOCATIONS`), 2.1 weiter über die Regionswahl. Alte Werte `PRO` (Entwurf, Table-Job) werden über `modelKeyOf()` zu NB3.
- Preise (Model Garden, 2026-12-08): NB3 = 2.1 = 1K $0.034, 2K $0.05, 4K $0.113, 8K $0.34 → CHF 0.027/0.04/0.091/0.274. Fallback NB 2 (3.1 Flash Image) eigene Preise (2K $0.101, 4K $0.15). Pro war 2K $0.134, 4K $0.24.
- Transparenter Hintergrund (nur NB3): Knopf "Transparent" → `imageConfig.background: TRANSPARENT` + PNG. Thumbnails mit Alpha bleiben PNG (`imageHasAlpha`), Schachbrett hinter Table-Karten, Viewer und Grossansicht.
- Seitenverhältnisse 4:1, 1:4, 8:1, 1:8 nur bei NB3; beim Wechsel auf 2.1 nächstes gültiges (`renderRatioOptions`, `ratioForModel`).
- Inpaint mit NB3: Basis + Maske nativ (`imageMetadata.referenceType` `BASE_IMAGE`/`MASK`, Maske binär, PNG, exakt Basisgrösse, `binaryMaskB64`). Lokales Zusammensetzen bleibt. 2.1/Fallback weiter mit rot markierter Kopie.
- NB3-Werkzeuge (`#nb3Modal`; Table: Stern-Knopf oben rechts, wirkt auf Print #1; Classic: "✦ NB 3 tools" unter jedem Bild):
  - Remove background (Cut-out), Split into layers (je Ebene ein Print), Layered SVG (`task: SVG_LAYERING`, 1K, nutzt den Prompt; SVG im Print gespeichert, Viewer-Knopf "SVG"), Upscale 4K/8K (`task: UPSCALE`; 8K braucht ≥ ~2K Quelle, 8K als JPEG q92 ausser bei PNG-Quellen).
  - Kosten: Schätzung vorab, Abrechnung nach `usageMetadata` (Input $1.50/M, Text+Thinking $7.50/M, Bild $30/M).
- Feldnamen aus google-genai 3.8.0 (Vertex-Konverter) und Googles NB3-Notebook übernommen; Doku-Seiten (ai.google.dev, docs.cloud.google.com) waren aus der Session nicht erreichbar.
- Playwright mit gemockter Vertex-API: 30/30 Prüfungen (Endpunkt/ID, Transparenz, Ratios, Preise, Ebenen, Upscale, SVG, Inpaint-Maske binär, Classic-Werkzeug, PRO-Entwurf → NB3).

# Offen
- Nicht gegen echtes Vertex getestet: ob NB3 auf `generateContent` alle Felder so annimmt (Notebook nutzt die Interactions-API, sagt aber, generateContent funktioniere). Bei 400 zuerst `thinkingConfig` bzw. `imageOutputOptions` prüfen.
- Ob NB3 auch regional (us-central1) läuft, unbekannt; bewusst global.
- 8K auf dem iPhone ungetestet (Dekodieren ~270 MB). Bei Abstürzen Diagnostics (`nb3-tool`) prüfen.
- Ebenen-Antwort: Annahme, dass jede Ebene ein eigener `inlineData`-Teil ist; ohne `candidatesTokensDetails` wird pro Bild nach Preisliste abgerechnet.
- Layout der neuen Knöpfe nicht auf dem Gerät angesehen (Tailwind-CDN in der Session gesperrt).
