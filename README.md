# PRX Safe-Area Testbild ohne Bottom Navigation

Minimaltest ohne Leaflet, ohne Service Worker, ohne App-Logik und ohne Bottom Navbar.

## Zweck

Prüfen, ob die Bottom-Navigation den unteren Rand scheinbar blockiert oder ob iOS selbst den Web-Viewport oberhalb des schwarzen Bereichs beendet.

## Kontrolle

- Blauer Rand unten = Ende des verfügbaren Web-Viewports.
- Wenn unter dem blauen Rand wieder schwarzer Bereich bleibt, ist dieser Bereich außerhalb des Web-Viewports.
- Wenn das Testbild jetzt bis ganz unten läuft, war die Bottom-Navbar der Störfaktor.
