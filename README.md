# North America map

Address search and turn-by-turn directions across North America, in a single HTML file with no build step.

**Live site:** https://garfieldking45.github.io/north-america-map/

## Features

- Drive, bike and walk routes with up to 10 addresses, reordered by dragging
- Search that forgives typos
- Home, Work and favorites, saved in your browser only
- Gas cost estimate and an elevation chart for each route
- Live navigation with voice, rerouting and a choice of vehicle icon

## Run it locally

Open `index.html` in a browser. You need an internet connection.

## Services it uses

| Job | Service |
| --- | --- |
| Map drawing | MapLibre GL JS |
| Map tiles | OpenFreeMap, using OpenStreetMap data |
| Satellite view | Esri World Imagery |
| Address search | Esri geocoder, with Nominatim as a backup |
| Elevation | FOSSGIS Valhalla |
| Routes | FOSSGIS Valhalla, with the OSRM demo server for long drives |

These are free public servers with fair use limits. Switch to your own API keys before sending the site heavy traffic.

## Limits

Travel times do not include live traffic. Live navigation needs location access and an https address.
