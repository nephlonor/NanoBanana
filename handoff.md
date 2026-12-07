MODELL: opus
STATUS: DONE
PUSH: ja

# Ziel
1. Nano Banana 2.1 statt des alten Flash-Modells, als Standard; PRO bleibt die zweite Wahl.
2. 2K/4K-Auswahl wirkt: gespeicherte Bilder hatten immer nur 1K.
3. Prompt-Bibliothek mit kleiner Vorschau des zuletzt erzeugten Bilds.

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
- Inpaint bleibt bei max. 2048 px (Editor-Grösse), auch mit 4K. ImageEdit setzt bis 4K zusammen; das wäre ein eigener Schritt (Speicher auf iOS beachten).
