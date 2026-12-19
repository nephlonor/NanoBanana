MODELL: opus
STATUS: DONE
PUSH: ja

# Ziel
Meta Muse Video 2 (fal.ai) ersetzt den alten Knopf "OMNI (old)". Omni 1.1 bleibt unverändert (b66). Preis auf dem Generate-Knopf (b67). Muse-Referenzbilder max. 4096 px (b68). Wiederholung bei Meta-Ausfällen (b69). Video-Thumbnails in der History (b70). Muse-Videos komprimiert + fal-Upload (b71). Kompression schon beim Hinzufügen (b72). Video-Edits: Eingaben benennen, klare Filter-Meldung (b73). Omni-Fehlergrund, Muse-Original-Fallback (b74). Kurze Clips auf 4.3 s verlängert (b75). Kompression über mediabunny (b76). Kurze Clips: Ton mitverlängert, Spurlängen geprüft (b77). Verlängerte Clips ohne Ton (b78).

# Erledigt (b78)
- Rückmeldung: mit b77 bei kurzen Clips wieder `[value_error]`. Einzige Änderung gegenüber b76 auf diesem Weg war die neu kodierte, mit Stille aufgefüllte Tonspur → vermutlich die Ursache.
- Verlängerte Clips (< 4.5 s) gehen jetzt ohne Ton (mediabunny und Recorder-Weg). Längere Clips unverändert wie b76 (Ton kopiert/AAC).
- Ursache nicht gegen fal verifiziert (kein Key hier).

# Erledigt (b77)
- Rückmeldung: kurze Clips weiter `reference_videos[0] is 3.96 s`. Ursache vermutlich: Video verlängert, Tonspur blieb 3.96 s (Meta misst die kürzeste Spur).
- Ziel jetzt 4.5 s (`MUSE2_VIDEO_MIN_S`). Beim Verlängern wird der Ton neu kodiert und mit Stille aufgefüllt (`audio.process`).
- Nach der Konvertierung werden alle Spurlängen gemessen (`minDur` in diag `muse-video`); < 4.05 s → zweiter Durchgang ohne Ton, < 4.0 s → Fehler.
- Test (headless Chromium, https): 3.97 s → 4.50 s H.264, 24 fps. Ton dort weggelassen (kein AAC-Encoder in Chromium headless); auf echtem Gerät mit AAC nicht getestet.

# Erledigt (b76)
- Rückmeldung: 9-s-Clip, komprimiert 4.5 MB → Meta `[value_error]`; Original-Fallback dann zu gross inline. Befund: MediaRecorder schreibt fragmentierte MP4 (`moof`, teils mvhd-Dauer 0, variable fps) – vermutlich die Ursache von `value_error`.
- `vendor/mediabunny.min.mjs` (1.66.8, MPL-2.0, Lizenz in `vendor/mediabunny.LICENSE`), per `import()` nur bei Muse-Videos geladen.
- `museConvertMediabunny`: WebCodecs H.264, konstant 24 fps, ≤ 1280 px, 2.5 Mbit/s, Rotation eingerechnet, normale MP4 (`fastStart: 'in-memory'`), Ton AAC (kopiert wenn Quelle AAC), > 30 s gekürzt, < 4.3 s mit letztem Bild verlängert (`video.process`). Schneller als Echtzeit.
- Ersatz ohne WebCodecs: bisheriger MediaRecorder-Weg (`museCompressVideoRecorder`), Ausgabe danach mit mediabunny in normale MP4 umgepackt.
- Auf Wunsch ohne Test gemergt. Im abgebrochenen Playwright-Lauf lief noch der Recorder-Weg (vermutlich lieferte der Test-Server `.mjs` ohne JS-MIME-Typ); ungeprüft.

# Erledigt (b75)
- Rückmeldung: `video_duration_too_short` (3.966667 s, min 4.0). Clips unter 4.3 s (`MUSE2_VIDEO_MIN_S`) werden immer neu kodiert und mit dem letzten Bild (24 fps, Ton still) auf 4.3 s verlängert. Kachel zeigt die Länge ("✓ 720p · 4.3 s · …"). Original-Fallback entfällt für verlängerte Clips. Ohne MP4-Recorder: klare Meldung bei < 4.0 s.
- Test: 3.97-s-Clip → 4.29 s H.264, Bilder ab Ende identisch.

# Erledigt (b74)
- Omni: `omniFailureReason` las den user_input-Schritt (den eigenen Prompt) als "Grund". Jetzt nur Modell-Ausgabe; Rohantwort (gekürzt) in Diag `omni-failed`. Video-Ref-Hinweis: jede Person im Clip, auch nur eine Hand, kann blockieren.
- Muse: Fehlermeldung zeigt fal-Typ `[type]` und ctx; Diag `muse-failed` mit detail. Lehnt Meta mit komprimiertem Clip ab (4xx, "could not be processed …"), einmal mit Originaldatei (fal-Upload) neu.

# Erledigt (b73)
- Rückmeldung: Video-Edits ("add this 90's tv show robot to this video") werden alle abgelehnt; genauer Fehlertext nicht bekannt.
- Muse-Schema (alle Endpunkte) hat keinen Safety-/Moderations-Parameter; der Filter läuft bei Meta und ist per API nicht abschaltbar. Die App sendet nichts dazu.
- Prompt ohne @-Bezug bekommt vorn die Zuordnung ("@Video1 is the video to edit; @Image1 is the reference image …"), wie es das Schema verlangt.
- Clip-Prüfung vorab: jeder Clip ≥ 4 s, Edit-Summe ≤ 30 s (Dauer aus den Metadaten beim Hinzufügen, nach Kompression max. 30 s).
- `content_policy_violation` → Meldung mit Kategorien, Hinweis auf benannte Figuren/Serien/Marken/Personen; Diag `muse-blocked`.

# Erledigt (b72)
- b71-Deploy war an einer GitHub-Störung gescheitert ("Fetching artifact metadata failed"); Re-run scheitert dann an doppeltem Artefakt → neuen Lauf per `workflow_dispatch` starten.
- Video-Referenzen werden direkt beim Hinzufügen (auch aus Entwurf wiederhergestellte) im Hintergrund komprimiert, eines nach dem anderen (`museStartCompress`, Cache `museCompressCache` nach Upload-ID). Kachel zeigt "compressing n%" → "✓ 720p · x MB". Generate nimmt das Ergebnis, wartet auf eine laufende Kompression, wiederholt eine fehlgeschlagene. Original bleibt für Omni.
- Abgebrochene Aufnahme (App im Hintergrund) gilt als Fehler statt halbem Clip; beim Zurückkehren läuft die Wiedergabe weiter.

# Erledigt (b71)
- Rückmeldung: "Load failed … ~27.1 MB" bei Video-Referenz. Ursache: Clip als base64 im JSON.
- `museCompressVideo`: Video-Referenzen (nur Muse) werden auf dem Gerät neu kodiert, wenn lange Kante > 1280, Bitrate > ~4 Mbit/s, kein MP4/MOV oder > 30 s: Canvas + MediaRecorder, H.264 (MP4), 2.5 Mbit/s, Ton über WebAudio. Nur H.264-Recorder (Chromium-"video/mp4" kann VP9 sein → dann kein Re-Encode). Verweigert iOS unstummes Abspielen ohne Tipp → Bild ohne Ton. Echtzeit: Dauer = Cliplänge, App muss offen bleiben (Status zeigt %).
- `falUpload`: alle Muse-Referenzen (Bilder und Videos) gehen in den fal-Speicher (`rest.fal.ai/storage/upload/initiate?storage_type=fal-cdn-v3` → PUT `upload_url` → `file_url`, wie @fal-ai/client 1.11). Anfrage trägt nur URLs. Scheitert der Upload: inline (komprimiert); > 20 MB → klare Meldung.
- Test (Chromium): 1080p/20 Mbit/s 6 s, 14.4 MB → 0.8 MB, 1280×720 H.264 + Ton; Upload-Fallback ok; Diag `muse-video`, `muse-upload`.

# Erledigt (b70)
- History: Videos zeigen ein Standbild (bei ~1/3 der Länge, max. 1 s; JPEG, lange Kante 768) mit rundem Play-Knopf. `makeVideoThumb` beim Speichern (`addToHistory`); ältere Videos ohne Thumbnail werden im Hintergrund nachgezogen (`backfillThumbs`, eines nach dem anderen). Ohne dekodierbares Bild (Timeout 12 s) bleibt die bisherige Kachel.
- Playwright: Thumbnail neu und nachgezogen ok; Layout nur mit Tailwind (in der Session gesperrt) nicht ansehbar.

# Erledigt (b69)
- Rückmeldung: 5 s klappt live, 10 s/20 s enden mit "Downstream service unavailable". Laut fal-Doku `downstream_service_unavailable` (HTTP 500): Partner-Backend (Meta) nicht erreichbar; 5xx werden von fal nicht verrechnet.
- `generateMuse` schickt bei vorübergehenden fal-Fehlern (`FAL_RETRY_TYPES`, sonst 5xx) bis zu 3 Mal neu (Pause 10 s, 20 s), Status "try n/3", Diag `muse-retry`. Danach klare Meldung (nicht verrechnet, später/kürzer versuchen). Fehlertyp aus `detail[].type` bzw. `error_type`/`X-Fal-Error-Type`.
- Preis bestätigt: fal-Modellseite nennt $0.08/s (5 s = $0.40).

# Erledigt (b68)
- Muse 2: Referenzbilder über 4096 px (Breite oder Höhe) werden vor dem Senden verkleinert (`museFitImage`, Seitenverhältnis bleibt, JPEG q92 bzw. PNG bei Transparenz). Nur für die Anfrage; das Upload-Original bleibt. Omni/Bilder unberührt. Diag: `muse-fit`.

# Erledigt (b67)
- Im Video-Modus zeigt der Generate-Knopf den Preis vorab: Muse 2 "CHF x (n s)" nach gewählter Länge, Omni 1.1 "max. CHF x (≤ 10 s)" nach Auflösung (abgerechnet wird danach die echte Länge). Aktualisiert bei Modus-, Modell-, Längen- und Auflösungswechsel; Bild/Inpaint ohne Preis.

# Erledigt (b66)
- Video-Knöpfe: OMNI 1.1 | MUSE 2. "OMNI (old)" ist weg; ein Entwurf mit dem alten Omni öffnet mit Omni 1.1. Der interne Fallback von 1.1 auf das alte Omni ist unverändert.
- Einstellungen: neues Feld "fal.ai key" (`nanobanana_fal_key`, nur im Browser), Link zum fal-Dashboard. Statuszeile zeigt "fal ✓". Muse 2 braucht nur den fal-Key, keine Google-Anmeldung/Projekt.
- Muse 2 über die fal-Queue: POST `queue.fal.run/meta/muse-video-2/<task>` mit `Authorization: Key …`, Medien als data:-URI. Aufgabe nach Referenzen: keine → text-to-video, 1 Bild → image-to-video, mehrere → reference-to-video (max. 20), Video → video-to-video (max. 5) oder continue-video (Auswahl "Edit clip"/"Continue clip", nur sichtbar mit Video-Referenz).
- Länge 4–30 s (Auswahl, Standard 5 s), 720p fest; Seitenverhältnisse 16:9, 9:16, 1:1, 4:3, 3:4, 21:9 (Omni weiter nur 16:9/9:16, Liste wird beim Modellwechsel neu gebaut). Bei Bild-/Video-Referenz wählt das Modell das Verhältnis selbst.
- Wiederherstellbar wie Omni: request_id + status_url/response_url als Job in IndexedDB (`provider: 'fal'`), `resumeJobs` holt fertige Clips nach, laufende in einem Slot. Fehlschlag → Gutschrift zurück.
- Preis: $0.08/s (CHF 0.065/s) x gewählte Länge. Quelle: Drittanbieter-Übersicht 2026-12, auf der fal-Modellseite steht kein Preis; fal hatte 50 % Rabatt bis 2027-01-01.
- Schema aus fal-OpenAPI (`fal.ai/api/openapi/queue/openapi.json?endpoint_id=meta/muse-video-2/<task>`). CORS von queue.fal.run und v3.fal.media geprüft (ok).
- Playwright (gemockt): Endpunkt, Key-Header, Felder je Aufgabe, Abspielen, Wiederherstellung, Omni-Verhältnisse.

# Offen
- b76 ungetestet: mediabunny-Weg auf iPhone/Chrome prüfen (Diag `muse-video` → `via: 'mediabunny'`; Fehler unter `mediabunny`).
- Nicht gegen echtes fal getestet (kein Key in der Session). Bei Fehlern: Meldung im Slot zeigt fal `detail`.
- Kompression auf dem iPhone und fal-Upload live ungetestet (CORS der `upload_url` nicht prüfbar ohne Key). Bei Problemen Diag `muse-video`/`muse-upload` ansehen.
- Muse-Ablehnung "The request could not be processed. Check the prompt and inputs." bei Edit mit Video+Bild: Ursache unbekannt; nach b74 Typ in Meldung/Diag ansehen.
- Ob 10 s+ mit Wiederholung durchkommt, live ungeprüft. Falls lange Clips dauerhaft scheitern: Problem bei Meta/fal, nicht in der App (Diag `muse-retry` zeigt Typ).
