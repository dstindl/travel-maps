# travel-maps

Offline-Kartendateien für die App „Asien-Auszeit 2027“ (dstindl/travel-manager).

- `regions.json` – Kartengebiete (gerundet, ohne Namen und Daten): `overview` grobe Übersicht, `base` Grundkarte je Land, `regions` Straßen im Detail
- `maps/*.pmtiles` – Kartendateien je Gebiet, erzeugt vom Ablauf `.github/workflows/maps.yml`
- `maps.json` – Übersicht mit Größen und Stand
- `lib/` – Kartenbausteine (protomaps-leaflet, pmtiles)

Kartendaten: © OpenStreetMap-Mitwirkende (ODbL), aufbereitet von Protomaps.
