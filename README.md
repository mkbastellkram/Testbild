# PRX Safe-Area Scroll-Test

Minimaltest als normale scrollbare Safari-Webseite.

## Unterschied zu den vorherigen Tests

- Kein `position: fixed` auf dem App-Root
- Kein `overflow:hidden` auf body
- Dokument ist absichtlich höher als der Viewport
- Bottom-Nav ist fixed, aber die Seite bleibt scrollbar
- Kein Leaflet
- Kein Service Worker

## Zweck

Prüfen, ob Safari bei normalem Dokumentfluss mehr Displayfläche freigibt als bei einer starren Fullscreen-App.

## Kontrolle

- Seite scrollen.
- Adress-/Toolbar-Verhalten beobachten.
- Blauer Rand zeigt das sichtbare Viewport-Ende.
- Prüfen, ob die Bottom-Nav tiefer sitzt oder ob weiterhin ein schwarzer Bereich bleibt.
