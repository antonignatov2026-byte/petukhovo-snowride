# Петухово · Снежный ход
Mobile-first first-person winter driving game. Six stylized vehicles, sit/start/stop state machine, keyboard and multitouch controls, collisions, recovery, mini-map and checkpoints.

## Run
Serve this folder with any static HTTP server. No build, tracking, credentials, geolocation or runtime CDN. Three.js 0.187.0 is vendored (MIT, vendor/THREE-LICENSE.txt).

## Geography and research
- Real Petukhovo, Kurgan Oblast, Russia; origin 55.066 N 67.890 E.
- map.json: simplified local-coordinate derivative of OpenStreetMap roads and building footprints; © OpenStreetMap contributors, ODbL 1.0: https://www.openstreetmap.org/copyright and https://opendatacommons.org/licenses/odbl/1-0/
- Source extract: https://www.openstreetmap.org/api/0.6/map?bbox=67.880,55.060,67.902,55.072 retrieved 2026-12-05. Converted to meters and filtered near the playable area. 151 road ways, 684 building footprints. Derived database is available as map.json under ODbL; building appearances are original stylization.
- Visual reference studied: Petukhovo museum panorama https://pmuzei.blogspot.com/p/blog-page_8.html (discovered through Yandex Images). Low-rise blocks, scattered detached houses, colored pitched roofs and flat horizon. No source photographs redistributed.

Street names and geographic arrangement are from OSM. Roofs, facades, vegetation, snow, heights where absent and vehicles are approximate. Not a photorealistic replica or navigation aid. Petushki not placed because location was not confirmed. Vehicle labels describe styling inspiration, not licensed BRP/Can-Am/Yamaha reproductions.

## Design
Winter expedition instrument panel: frost #e9f0f3, glacial sky #c5dce9, petrol #173c50, amber #e8a34b. Georgia display, Verdana controls, monospace instrument speed. Signature: the cockpit stays first-person while a real street map guides a snowy route.

## License
Original game code: MIT. OpenStreetMap-derived database: ODbL 1.0. Three.js: MIT (separate notice).

## Verification
Playwright Chromium: all six vehicle selections, no acceleration before seating/start, engine start, real acceleration, steering, braking to zero, stopping engine and road recovery. Desktop 1280×800 and mobile 390×844 screenshots inspected. Published Pages returned HTTP 200; an on-road drive reached the next checkpoint (cp 2) without teleporting. Browser pageerror list empty in the six-vehicle test. Mobile graphics use static geometry batching and capped pixel ratio. Real-device frame rate remains device-dependent; QA used software WebGL.
