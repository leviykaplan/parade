# Car Menorah Parade — synced music

Everyone opens the site, taps Join, and hears the same track at the same moment.

- `public/index.html` — listener page (clock sync + drift correction)
- `api/time.js` — server clock endpoint
- `public/music/tracks.json` — `startTime` (ISO) and `tracks: [{title, file, duration}]` (duration in seconds)
