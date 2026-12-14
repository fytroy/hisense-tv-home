# Hisense TV Home

A minimal dark, remote-friendly TV home screen: clock, weather, 12 app tiles. Static page, no build step.

Live: https://hisense-tv-home.vercel.app (auto-deploys on push to main)

- Arrow keys move, OK opens. Up from the top row reaches **Settings** (city, 12/24h clock, logos or letters, screensaver, show/hide and reorder tiles). Settings are saved in the browser.
- Remembers the last tile you opened. Back key closes settings. Dim moving-clock screensaver after idle.
- Default tiles/cities live at the top of the script in `index.html`. Logos come from simple-icons; missing ones fall back to a letter.
- Includes a web manifest and service worker for browsers that support installing it.
