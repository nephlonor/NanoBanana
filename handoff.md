MODELL: opus
STATUS: DONE
PUSH: ja

# Ziel
1. Nano Banana 2.1 statt des alten Flash-Modells, als Standard; PRO bleibt die zweite Wahl.
2. 2K/4K-Auswahl wirkt: gespeicherte Bilder hatten immer nur 1K.
3. Prompt-Bibliothek mit kleiner Vorschau des zuletzt erzeugten Bilds.
4. Inpaint setzt bis 4K zusammen (statt max. 2048 px).

# Erledigt (b61)
- Malen und API-Anfrage bleiben in Editor-Grösse (≤ 2048 px). Zusammengesetzt wird in der Auflösung der Quelle, begrenzt durch die Wahl nach Fläche: 2K ≈ 2048² (+2 %), 4K = 4096² (= iOS-Canvas-Maximum). 16:9/21:9 behalten so die volle Breite (z. B. 4096 × 2304 bei 4K, 2757 × 1551 bei 2K).
- Neue Felder: Snapshot/`gen`/`histRec.inpaint` tragen `full`, `fw`, `fh` (nur wenn grösser als Editor-Grösse); Table-Masken (`content.mask`) tragen `sw`, `sh` und nur bei Quellen über 4096² eine 4096²-Kopie `full`, sonst ist `content.url` die volle Quelle. Ohne diese Felder (ältere Masken/History) wird wie bisher in Editor-Grösse gemischt.
- Helfer: `inpaintFullFrom`, `inpaintOutFields`, `inpaintIsBig`, `inpaintFullPart`. `compositeInpaint` mischt bei `full` in voller Grösse; Maske darf ein Canvas sein.
- `compositeInpaintCanvas` arbeitet in EINEM Canvas (Maske → source-in Rohbild → destination-over Original) statt drei; spart bei 4K zwei 64-MB-Canvases. Feder-Obergrenze wächst mit der Grösse.
- Ergebnis über ~2K als JPEG q0.95 (4K-PNG eines Fotos wären 30–50 MB), darunter weiter PNG. Rohbild wird höchstens in Ausgabegrösse gespeichert.
- Re-Blend (Classic-Slot, aus History, Table "Edit original mask") mischt in voller Grösse neu; Vorschau bleibt in Editor-Grösse. Table ↔ Classic übergibt die volle Quelle.
- In Playwright geprüft (gemockte API): Classic 4096×2304 @4K/@2K, 6000² → 4096², 1024² bleibt 1024; Table 4096², 5000² (Kopie), alte Maske (2048), Re-Blend 4K, Übergabe Table → Classic; Pixel innen/aussen korrekt.

# Erledigt (b60)
- Prompt-Bibliothek: Lesezeichen-Knopf links vom Table-Prompt, "Prompt library" unter dem Classic-Prompt. Dialog `#plModal`: "Save current prompt", Liste nach letzter Nutzung, Antippen setzt den Prompt (Table und Classic bleiben synchron), ✕ entfernt nach Rückfrage.
- Speicher: localStorage `nb_prompt_lib`, je Eintrag Text + 120-px-JPEG (quadratisch beschnitten, ~1–4 KB).
- Vorschau: neuestes Bild mit genau diesem Prompt (diese Sitzung, sonst aus der History); ohne Treffer das neueste Bild überhaupt. Jedes neue Bild in der History (`addToHistory` → `plNoteResult`) aktualisiert die Vorschau eines gespeicherten Prompts mit gleichem Text; "[inpaint] " wird dabei ignoriert.
- In Playwright geprüft: Speichern, Vorschau, Neuladen, Übernehmen, Löschen, Classic-Knopf.

# Erledigt (b59)
- Ursache 1K: Gemini 3 Pro Image und Nano Banana 2.1 schicken vor dem fertigen Bild bis zu zwei Entwurfsbilder (`thought: true`, 1K). `attemptGenerate` und `extractMediaFromResult` nahmen das ERSTE Bild der Antwort, also den Entwurf. Neu: `pickFinalImagePart()` nimmt das letzte Bild ohne `thought`. Die Anfrage selbst (`imageConfig.imageSize`) war korrekt.
- `MODELS.FLASH` = `gemini-nano-banana-2.1` (Schlüssel bleibt FLASH, damit Entwürfe, Preise und alte History-Einträge passen). Antwortet Vertex mit 404/"was not found", nimmt `callApi` für den Rest der Sitzung `gemini-3.1-flash-image` (`MODEL_FALLBACK_IDS`, Diagnose `model-fallback`).
- Standard ist 2.1 (`currentModel = "FLASH"`), Knopf "2.1" steht vorne. Ältere Entwürfe (ohne `modelDefaultV: 2`) stellen ihr PRO nicht mehr her.
- Anzeige "NB 2.1" (bzw. "NB 2" nach Fallback) in Status und History.
- Grössenkontrolle: Classic zeigt am Ergebnis die gelieferte Grösse, gelb bei < 90 % der langen Kante von 2K/4K; Table zeigt dann einen Toast. Beides wird als `size-short` protokolliert.
- Mit gemockter Vertex-Antwort (Entwurf 1024 + Ergebnis 2048, 404 auf 2.1) in Playwright geprüft: Ergebnis 2048 × 2048, Fallback greift.

# Offen
- Vertex-ID von Nano Banana 2.1 nicht direkt bestätigt (Docs aus der Session nicht erreichbar). `gemini-nano-banana-2.1` steht so in der Gemini-API- und Firebase-Liste. Zeigt die History "NB 2" statt "NB 2.1", hat Vertex die ID abgelehnt.
- Preise für 2.1 nicht neu geprüft (`PRICING.image.FLASH` = alte NB2-Werte).
- 4K-Inpaint auf dem iPhone nicht real getestet: Spitze beim Zusammensetzen ca. Rohbild + Quelle dekodiert + ein 4K-Canvas (~190 MB). Bei Abstürzen Diagnostics-Bericht (`inpaint-blend`) prüfen.
- Speicher: 4K-Inpaints legen volle Quelle + Rohbild in History und Table ab (je mehrere MB).
