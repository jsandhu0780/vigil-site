# Vigil: Live Earth

A calm, personal view of the living planet. Live earthquakes, storms, wildfires, volcanoes, satellites, flights and undersea cables on a 3D globe, plus **Threads**: an engine that explains how those events connect to infrastructure and to the places you care about.

Expo SDK 58 · Expo Router · TypeScript · MapLibre GL (globe projection) in an Expo DOM component · satellite.js (SGP4).

**[Support](https://jsandhu0780.github.io/vigil-site/)** · **[Privacy policy](https://jsandhu0780.github.io/vigil-site/privacy.html)**

This repository holds Vigil's support and privacy pages, and this overview of how the app works. The app's source code is kept separately, so file names below refer to that codebase.

## Tabs

| Tab | What it does |
|---|---|
| **World** | Full-screen 3D globe with glowing, pulsing quakes, hazards, storm tracks, live satellites (ISS with ground track), flights, undersea cables, day/night terminator and your place rings. Idle drift, tap anything for detail, layer panel, horizontal Threads strip. |
| **Pulse** | "The world, right now": one-sentence summary, stats, Threads cards, and a filterable stream of every event with distance to your nearest place. |
| **Atlas** | A light, editorial geography encyclopedia: eight chapters (Planet Earth to Maps & Measurement) with globe fly-ins, the seven continents, five oceans, world records, a 120-term glossary, and every country A–Z with live Wikipedia summaries, World Bank indicators compared with the world average, ranks, neighbours and a view from space. Plus learning on the globe: a daily Postcard (a place, why it looks the way it does, three facts, then a 3D fly-in), Pinpoint (5 daily places to drop a pin on, scored by distance, with a streak), three guided Journeys (Ring of Fire, Himalaya, Green Sahara), and "Why is it here?": press and hold anywhere on the World globe for its climate, elevation, plate and quake history. |
| **Sky** | "Look up": live sky dome of satellites above you, ISS position/speed, 3-day pass predictions for ISS, Tiangong and Hubble with naked-eye visibility, and a 5-minute reminder notification per pass. |
| **Places** | Pin home, family abroad or a trip. Each place has a watch radius (50–1000 km), shows "All calm" or what's inside the ring, and triggers a local alert for new M4+ quakes. |

**Public cameras** (layer off by default, loaded on demand): only cameras that agencies publish for the public. Never private, home, shop or unsecured cameras. Tap a ring for a live still that refreshes on the agency's schedule (plus live video where Caltrans offers it). Event sheets show "Live views nearby" within 150 km.

Detail sheets: `camera/[id]`, `event/[id]` (haptics scale with magnitude, threads, distances from your places, nearby events, source, share), `sat/[id]`, `flight/[id]`, `place-new` (search via Open-Meteo geocoding or current location).

## Architecture: how data gets into the app

Vigil has **no backend, no accounts and no API keys**. The phone calls each public source directly, normalises the result, and does the analysis (Threads, satellite positions, moon and planets, climate class) on the device.

```mermaid
flowchart LR
  subgraph SRC["Public sources"]
    LIVE["Live feeds<br/>USGS · NASA EONET · GDACS<br/>CelesTrak · OpenSky"]
    SLOW["Slow-changing data<br/>TeleGeography · PB2002 plates<br/>USGS history · camera lists"]
    LOOK["On-demand lookups<br/>Open-Meteo · BigDataCloud<br/>Wikipedia · Apple geocoder"]
    TILES["Tiles and images<br/>OpenFreeMap · NASA GIBS · EOX<br/>AWS Terrain · flagcdn · mapsicon"]
  end

  subgraph APP["On the iPhone"]
    LIB["lib/feeds.ts, lib/geology.ts<br/>fetch + normalise"]
    CACHE[("AsyncStorage<br/>caches, places, settings")]
    STORE["lib/world.tsx<br/>shared store + timers"]
    CALC["On-device maths<br/>connections.ts · sky.ts · astro.ts"]
    BUNDLE["Bundled content<br/>countries.json · atlas.ts · atlasContent.ts"]
    UI["Screens<br/>World · Pulse · Atlas · Sky · Places"]
    GLOBE["Globe.tsx<br/>MapLibre in a web view"]
    WIDGET["Widgets<br/>via App Group"]
    NOTIF["Local notifications"]
  end

  LIVE --> LIB
  SLOW --> LIB
  LIB <--> CACHE
  LIB --> STORE
  STORE <--> CALC
  STORE --> UI
  STORE -->|JSON| GLOBE
  STORE --> WIDGET
  STORE --> NOTIF
  BUNDLE --> UI
  LOOK --> UI
  TILES --> GLOBE
  TILES --> UI
```

1. **Fetch.** `lib/feeds.ts` and `lib/geology.ts` request JSON with a timeout and map it to the types in `lib/types.ts`. Earthquakes and hazards both become a `VEvent`.
2. **Store.** `WorldProvider` in `lib/world.tsx` owns the shared data and the refresh timers. Screens read it with `useWorld()`.
3. **Derive.** Threads, place matches and the widget snapshot are recomputed when events change.
4. **Show.** Native screens render from the store. The globe runs in a web view and gets one JSON string per layer (`setEvents`, `setSatellites`, …); it calls back with `onReady`, `onSelect` and `onPoint`.

Lookups a single screen needs (climate, place name, Wikipedia) are fetched by that screen and skip the store.

If a source is down, the rest keep working. EONET and GDACS are requested separately, so either one alone still gives hazards.

## Data by feature

"Computed" means worked out on the phone with no request. "Bundled" means shipped inside the app.

### World (globe)

| Feature | Data | Source and how it's pulled | When |
|---|---|---|---|
| Basemap, borders, labels, coast glow, city lights | Vector tiles | OpenFreeMap `styles/dark` or `styles/positron` (OpenStreetMap data), restyled in `Globe.tsx` | Streamed |
| Earthquakes | Magnitude, depth, time, felt reports, tsunami flag, PAGER alert | USGS `summary/2.5_week.geojson`. Keeps the last 3 days, plus M4.5+ for the full week | Every 1 min and when the app is reopened |
| Storms and tracks, volcanoes, sea ice, wildfires, floods | Open events from the last 45 days | NASA EONET v3 `events?status=open&days=45` | Every 10 min |
| Wildfires, floods, cyclones, volcanoes, droughts, alert levels | Green / orange / red alerts | GDACS `geteventlist/SEARCH`. Merged with EONET: same kind within 75 km counts as one event and keeps the higher severity | Every 10 min |
| Satellites, ISS and its ground track | Orbital elements (OMM) | CelesTrak `gp.php`, groups `stations`, `visual`, `weather`, `gps-ops`, `science`. Positions **computed** with SGP4 (satellite.js) every second | Elements cached 6 h |
| Flights (off by default) | Position, altitude, speed, heading, callsign | OpenSky `api/states/all`, anonymous. Airborne only, thinned to 7,000 | Every 2 min, only while the layer is on |
| Undersea cables (off by default) | Cable routes and names | TeleGeography `cable-geo.json`. Loaded even with the layer off, because Threads uses it | Cached 7 days |
| Plate boundaries | PB2002 plates and boundaries (Bird 2003) | GeoJSON from `fraxen/tectonicplates` on GitHub | Cached 30 days |
| Great quakes since 1900 (off by default) | Every M7+ | USGS FDSN `event/1/query` | Cached 30 days |
| Public cameras (off by default) | Location, name, image URL | See [Public cameras](#public-cameras) | List cached 1 day |
| Daily imagery (off by default) | Yesterday's true colour | NASA GIBS, VIIRS on NOAA-20, gaps filled by NOAA-21, then the EOX mosaic | Streamed |
| 3D terrain (off by default) | Elevation tiles | AWS Terrain Tiles (Terrarium) | Streamed |
| Night side | Day/night line | **Computed** from the Sun's position | Every 1 min |
| Time replay | Events filtered by time | **Computed** from events already loaded; no extra request | — |
| Threads strip | Linked events | **Computed**, see [Threads](#threads-connection-engine) | When events change |
| Search | Countries, cities, live events | Countries **bundled**, events from the store, cities from Open-Meteo geocoding | As you type (300 ms pause) |

### Detail sheets

| Feature | Data | Source and how it's pulled |
|---|---|---|
| Event | Stats, distance from your places, nearby events, threads | The store. The source link opens the agency's page |
| Event: mini map | Satellite picture | EOX Sentinel-2 cloudless tiles |
| Event: Ground truth, what happened here before | Plate, nearest boundary, M7+ within 300 km | **Computed** from the cached plates and USGS history (quakes and volcanoes only) |
| Event: Live views nearby | Up to 4 cameras within 150 km | Camera list, loaded when the sheet opens |
| Satellite | Position, speed, passes | **Computed** from the CelesTrak elements |
| Flight | Altitude, speed, heading, country | OpenSky. "Flight details" opens FlightAware in the browser; no FlightAware data is pulled into the app |
| Press and hold: Why is it here? | Place name | BigDataCloud `reverse-geocode-client` |
| | Elevation | Open-Meteo `v1/elevation` |
| | Climate | Open-Meteo archive (ERA5 daily temperature and rain, 2020–24), turned into a simplified Köppen class on the phone |
| | Plate, boundary, past quakes, sun height, solar time | **Computed** |

### Public cameras

Only cameras that agencies publish for the public. The list is fetched the first time it's needed: layer on, or an event or camera sheet opened.

| Cameras | Source | Picture |
|---|---|---|
| Volcanoes | USGS AshCam API (`volcview.wr.usgs.gov`), only cameras with an image from the last 2 days | Still |
| Highways, British Columbia | DriveBC `api/webcams` | Still |
| Road weather, Finland | Fintraffic Digitraffic `weathercam/v1/stations` | Still |
| Freeways, California | Caltrans CWWP2, districts 3, 4, 7, 11, 12 | Still, plus a live stream where one answers |

An open camera reloads its still every 20–60 seconds, depending on how often the agency updates it. Images aren't cached.

### Pulse

Pulse makes no requests of its own. Everything comes from the store.

| Feature | Data |
|---|---|
| "The world, right now" sentence | **Computed** by `worldSentence()` from templates (no AI) |
| Stats, Threads cards, event stream | USGS + EONET + GDACS events and Threads |
| Distance to your nearest place, "mine" filter | **Computed** from your saved places |
| Pull to refresh | Reloads quakes and hazards; satellites and cables come from cache unless expired |

### Atlas

| Feature | Data | Source and how it's pulled |
|---|---|---|
| Chapters, continents, oceans, records, glossary | Hand-written text | **Bundled** in `lib/atlasContent.ts` |
| Country facts | Capital, area, languages, currency, borders | **Bundled** `data/countries.json`, from mledoze/countries |
| Population, GDP per person, life expectancy, urban and forest share | Latest value and year | **Bundled** in the same file, from the World Bank. Ranks are **computed** |
| Country summary | Lead paragraph | Wikipedia REST `page/summary`, on open. Saved for offline reading |
| Flags | PNG | flagcdn.com |
| Country, postcard and continent pictures | Blue Marble | NASA GIBS WMS |
| Today in geography | An event from this date | Wikipedia `feed/onthisday`, filtered by keywords on the phone and cached |
| Postcard of the day, word of the day | One item per day | **Bundled**, picked by date |
| Journeys and "See it in 3D" | Guided stops | Stops **bundled**; globe uses EOX imagery and AWS terrain |
| Pinpoint | 5 daily places, score, streak | Places **bundled**, same 5 for everyone each day; score **computed** from distance |
| Flag, capital and outline quizzes | 10 questions | Questions from the **bundled** countries; flags from flagcdn, outlines from `djaiss/mapsicon` on GitHub |
| Save for offline (Settings) | Summaries and flags for every sovereign country | Wikipedia and flagcdn |

### Sky

| Feature | Data | Source and how it's pulled |
|---|---|---|
| Your position | GPS, with permission | iOS location. Falls back to your first saved place, then Greenwich |
| Town name | City, region | Apple's geocoder, through expo-location |
| Satellites overhead | Height and direction | **Computed** from CelesTrak elements every 5 s |
| Station passes: ISS, Tiangong, Hubble | Next 72 h, and whether visible to the naked eye | **Computed**: SGP4, Sun height and Earth's shadow |
| Sun, Moon, planets, darkness score | Rise/set, phase, height, direction | **Computed** in `lib/astro.ts` |
| Meteor showers | 8 yearly showers | **Bundled** calendar; moonlight **computed** |
| Pass reminder | Alert 5 min before | Local notification, scheduled on the phone |

Weather isn't used: the darkness score covers twilight and moonlight, not clouds.

### Places, alerts and widgets

| Feature | Data | Source and how it's pulled |
|---|---|---|
| Add a place by name | City search | Open-Meteo geocoding |
| Add your current location | GPS and town name | iOS location and Apple's geocoder |
| What's inside the ring | Events within 50–1000 km | **Computed** from the store |
| 30-day history | Events that entered the ring | Logged on the phone while Vigil runs |
| Quake alert | New quake inside the ring, M4+ by default | **Computed** on each USGS refresh, then a local notification. Only works while the app is running; there's no push server |
| Widgets | Quakes in 24 h, strongest, places, next pass, darkness | The app writes a snapshot to a shared App Group. The widget only reads that; it makes no requests, so it's as fresh as the last time the app ran |

### Endpoints

Every host the app contacts for data, all over HTTPS GET without a key:

| Provider | Host | Called from |
|---|---|---|
| USGS | `earthquake.usgs.gov`, `volcview.wr.usgs.gov` | `feeds.ts`, `geology.ts` |
| NASA | `eonet.gsfc.nasa.gov`, `gibs.earthdata.nasa.gov` | `feeds.ts`, `atlas.ts`, `Globe.tsx`, Atlas screens |
| GDACS | `www.gdacs.org` | `feeds.ts` |
| CelesTrak | `celestrak.org` | `feeds.ts` |
| OpenSky | `opensky-network.org` | `feeds.ts` |
| TeleGeography | `www.submarinecablemap.com` | `feeds.ts` |
| DriveBC, Caltrans, Digitraffic | `www.drivebc.ca`, `cwwp2.dot.ca.gov`, `tie.digitraffic.fi`, `weathercam.digitraffic.fi` | `feeds.ts`, `CameraImage.tsx` |
| Open-Meteo | `geocoding-api.open-meteo.com`, `api.open-meteo.com`, `archive-api.open-meteo.com` | `feeds.ts`, `atlas.ts` |
| BigDataCloud | `api.bigdatacloud.net` | `here.tsx` |
| Wikipedia | `en.wikipedia.org` | `countries.ts`, `today.ts` |
| GitHub (plates, outlines) | `raw.githubusercontent.com` | `geology.ts`, `quiz/[kind].tsx` |
| Map tiles | `tiles.openfreemap.org`, `tiles.maps.eox.at`, `s3.amazonaws.com` | `Globe.tsx`, `eventParts.tsx` |
| Flags | `flagcdn.com` | `countries.ts` |
| MapLibre worker script | `unpkg.com` | `Globe.tsx` |

Picture and stream URLs returned by the camera lists and Wikipedia can point to other hosts.

## Threads (connection engine)

`src/lib/connections.ts` runs on the phone with fixed rules, no AI:

| Thread | Rule | Uses |
|---|---|---|
| Infrastructure | M5+ quake within 120 km of an undersea cable (names the cables) | USGS + TeleGeography |
| Tsunami flag | M6+ quake with the USGS tsunami flag | USGS |
| Swarm | 4+ quakes within 120 km in 48 h | USGS |
| Near you | Any event inside a place's ring (quakes count for 48 h) | All events + your places |
| Compound risk | Different hazard types within 400 km of each other | EONET + GDACS |

## What's stored, and what leaves the phone

**Stored on the phone (AsyncStorage):** places, layers, settings, quiz scores, 30-day place history, and the caches above. Deleting the app deletes it.

**Sent to other services:**

| What | To | When |
|---|---|---|
| Your GPS position | Apple's geocoder | Sky, a satellite sheet, or "Use my current location" |
| The point you press and hold | BigDataCloud, Open-Meteo | Only on press and hold |
| City search text | Open-Meteo | Search and Add a place |
| Country names | Wikipedia | Opening a country, or saving for offline |
| Map area in view | Tile servers | Moving the globe |

Every service also sees the phone's IP address. The map engine's worker script is loaded from unpkg.com, pinned to the installed MapLibre version.

## Data credits

- **Earthquakes and volcano cameras:** USGS, Alaska Volcano Observatory
- **Hazards:** NASA EONET, GDACS
- **Satellites and flights:** CelesTrak, The OpenSky Network
- **Undersea cables:** TeleGeography Submarine Cable Map
- **Tectonic plates:** PB2002 (Bird 2003), via fraxen/tectonicplates (ODC-BY)
- **Maps:** © OpenStreetMap contributors (ODbL), OpenFreeMap, MapLibre
- **Imagery and terrain:** NASA GIBS, Sentinel-2 cloudless 2016 by EOX (CC BY 4.0, contains modified Copernicus Sentinel data), AWS Terrain Tiles
- **Cameras:** DriveBC (Open Government Licence – British Columbia), Fintraffic Digitraffic (CC BY 4.0), Caltrans
- **Countries:** mledoze/countries (ODbL), World Bank (CC BY 4.0), Wikipedia (CC BY-SA), flagcdn, djaiss/mapsicon
- **Weather archive, elevation, place names:** Open-Meteo (CC BY 4.0), BigDataCloud
