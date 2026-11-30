MODELL: sonnet
STATUS: DONE
PUSH: ja

# Ziel
App crasht (iOS-PWA wird beendet) bei "Clear Table" und beim Öffnen gewisser Masken. Ursache: Speicher. Aufbau prüfen und verbessern.

# Erledigt (b56)
- Table-Speicher umgebaut: Bildinhalt ({url, mask, gen}) liegt pro Version einmal in IndexedDB (`tbuv:…`, alte `tbl:<id>` werden weiterverwendet), im RAM nur Thumbnails (`tbth:<v>`). Table-Items und Undo-Snapshots zeigen per Key `v` darauf. Clear Table, Papierkorb, Undo/Redo kopieren oder schreiben keine Bilddaten mehr. Nicht mehr referenzierte Versionen löscht `tbGc()`.
- Alle Table-IndexedDB-Zugriffe laufen nacheinander über eine Queue (`tbEnqueue`); Inhalt wird vor dem Layout geschrieben, das auf ihn zeigt.
- Volle Bilder werden nur bei Bedarf gelesen: Generate (Job merkt sich nur Keys), Viewer, Compare (als blob:-URL), Masken-Editor, Wechsel nach Classic.
- Masken-Editor: Undo speichert nur Alpha, lauflängen-codiert (statt 16 MB RGBA pro Strich), Vorschau nutzt wiederverwendete Canvases und rechnet max. einmal pro Frame, Canvases werden beim Schliessen freigegeben, Raw-Output nur in Editorgrösse gehalten.
- Wegwerf-Canvases (Thumbs, Composite, Marked) werden sofort freigegeben.
- History: neuer leichter Index-Store `hmeta` (DB-Version 4) für Liste, Zähler und Trim; vorher wurde bei jedem Start und jeder Generierung jedes Vollbild gelesen. Einmaliger Aufbau aus den alten Records.
- Classic: Vorschau-Grid ohne Data-URLs in innerHTML/onclick; beim Start nur Video-Referenzen wiederherstellen (Bilder kommen immer aus der Table-Auswahl); beim Wechsel zur Table werden Classic-Kopien und Inpaint-Canvases freigegeben.
- Geprüft in Headless-Chromium: Import, Masken neu/bearbeiten/re-blend, Generate (gemockt), Classic-Roundtrip, Clear/Undo/Redo auch über Reload, Compare, Viewer, Papierkorb+GC, History, Migration von b55-Daten. JS-Heap nach Reload mit 6 grossen Bildern: 98 MB → 2 MB.

# Offen
- Auf dem iPhone testen: Clear Table, Masken öffnen (v. a. grüne/generierte Masken mit Feather-Slider), Undo nach Reload.
- Erster Start nach dem Update baut History-Index und Table-Thumbs einmal aus den alten Daten auf (kann bei grosser History kurz dauern).
- Möglicher nächster Schritt: Bilder als Blob statt Base64-String in IndexedDB/History speichern (weniger Speicher beim Lesen und Generieren).
