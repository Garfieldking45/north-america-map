# North America map

Address search and turn-by-turn directions across North America, in a single HTML file with no build step.

**Live site:** https://garfieldking45.github.io/north-america-map/

## Run it locally

Open `index.html` in a browser. You need an internet connection.

## Services it uses

| Job | Service |
| --- | --- |
| Map drawing | MapLibre GL JS |
| Map tiles | OpenFreeMap, using OpenStreetMap data |
| Satellite view | Esri World Imagery |
| Address search | Esri geocoder, with Photon as a backup |
| Routes | FOSSGIS Valhalla, with the OSRM demo server for long drives |

These are free public servers with fair use limits. Switch to your own API keys before sending the site heavy traffic.

## Limits

Travel times do not include live traffic. Live navigation needs location access and an https address.
