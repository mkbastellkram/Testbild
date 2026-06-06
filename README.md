# PRX Safe-Area Testbild Repo

Minimaler Test ohne Leaflet, ohne Service Worker, ohne App-Logik.

## Zweck

Prüfen, ob iOS / GitHub Pages / PWA den Viewport und die Safe-Area korrekt darstellen.

## Dateien

- `index.html`
- `manifest.webmanifest`
- `README.md`

## Upload

In ein neues GitHub-Repository hochladen, GitHub Pages aktivieren:

Settings → Pages → Deploy from a branch → main → /(root)

## Test

URL aus GitHub Pages öffnen.

Kontrolle:
- Roter Rand oben muss am sichtbaren Viewport-Rand liegen.
- Gelber Rand links muss am linken Rand liegen.
- Grüner Rand rechts muss am rechten Rand liegen.
- Blauer Rand unten muss am echten unteren Displayrand liegen.
- Bottom Nav muss über dem Home-Indikator liegen.
- Die farbigen TV-Balken müssen hinter der Bottom Nav weiterlaufen.

Keine Leaflet-Fehlerquellen vorhanden.
