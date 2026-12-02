MODELL: sonnet
STATUS: DONE
PUSH: ja

# Ziel
App crasht (iOS-PWA wird beendet) bei "Clear Table" und beim Öffnen gewisser Masken. Ursache: Speicher. Aufbau prüfen und verbessern.

# Erledigt
## b56
- Table-Speicher umgebaut: Bildinhalt ({url, mask, gen}) liegt pro Version einmal in IndexedDB (`tbuv:…`, alte `tbl:<id>` werden weiterverwendet), im RAM nur Thumbnails (`tbth:<v>`). Table-Items und Undo-Snapshots zeigen per Key `v` darauf. Nicht mehr referenzierte Versionen löscht `tbGc()`.
- Alle Table-IndexedDB-Zugriffe laufen nacheinander über `tbEnqueue`.
- Volle Bilder nur bei Bedarf (Generate, Viewer, Compare, Masken-Editor, Classic).
- Masken-Editor: Undo lauflängen-codiert, Vorschau mit wiederverwendeten Canvases, Freigabe beim Schliessen.
- History: leichter Index-Store `hmeta` (DB v4) für Liste, Zähler, Trim.
- Classic: kein Data-URL in innerHTML; beim Start nur Video-Refs; Classic-Kopien in Table-Ansicht freigegeben.

## b57 (Nutzer meldet weiter Abstürze, Verdacht "voller Zwischenspeicher")
- Diagnose: Spur der letzten Aktionen in localStorage (`nb_diag_trail`), Sitzungsstatus (`nb_diag_session`). Endet eine Sitzung, während die App sichtbar war, wird sie beim nächsten Start als "unexpected end" gemeldet (`nb_diag_crashes`, letzte 5) + Toast.
- Einstellungen › Diagnostics: Speicher belegt/verfügbar, persistent ja/nein, Anzahl History/Table/Versionen/SW-Reste, Absturzberichte, "Copy report", "Clear undo history", "Recover & clear leftover results".
- `navigator.storage.persist()` wird beim Start angefragt.
- Import: Fotos nacheinander, je ein Decode (vorher alle parallel).
- Fertige Generierung: ein Decode für Grösse + Thumbnail, Thumbnail wird mit History geteilt.
- Inpaint: Raw-Output wird höchstens in 2048 px gespeichert (Ergebnis ist ohnehin ≤ 2048 px).
- "Clear Table" fragt per In-App-Dialog statt `confirm()`.
- Classic: fertige Ergebnis-Slots und Modal-Bild werden beim Wechsel zur Table bzw. beim Schliessen freigegeben.

## b58 (Bericht vom Gerät: 2680 gespeicherte Versionen bei 1 Bild, 11,3 GB, Absturz nach Clear Table, danach store-fail)
- Ursache: Altlasten früherer Builds; `tbGc()` wollte alle in EINER Transaktion löschen. Das blockierte die Queue (nichts ging mehr) und riss die Seite beim Clear Table mit.
- `tbGc()` löscht jetzt je 8 Keys pro Transaktion, jede Portion einzeln in der Queue mit Pause, nur bei sichtbarer App, nie zweimal parallel. Fortschritt in Diagnostics, Button "Clean up now".
- `tbTx` mit 30-s-Zeitlimit; Speicherfehler werden mit Namen protokolliert (`idb-error`, `store-fail` mit `err`), auch `idb-blocked`.

# Offen
- Nutzer: App offen lassen, bis Diagnostics "Cleanup: nothing to do" zeigt; dann neuen Bericht schicken.
- Nutzer soll nach dem nächsten Absturz Settings › Diagnostics › "Copy report" schicken. Der Bericht zeigt Speicherbelegung und die letzten Aktionen vor dem Absturz.
- Möglicher nächster Schritt je nach Bericht: Bilder als Blob statt Base64-String speichern; History-Limit (100 Bilder, bei 4K + Inpaint mehrere GB) verkleinern.
