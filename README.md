# Time Zones: ART and US

A PWA that lists times from 9:00 to 19:00 Argentina time (ART) converted to CST, EST, MST and PST, shown as a list of calendar style buttons.

## Features

* Pick a date: during US daylight saving time the labels switch to CDT, EDT, MDT and PDT on their own (it uses `Intl.DateTimeFormat` with IANA time zones).
* Interval of every 30 minutes or every hour.
* Tap a time slot and copy a line with all the time zones.
* Red "Install app" button at the top, hidden once the app is installed.
* Installable and usable offline (manifest and service worker).

## Run locally

Any static server works, for example:

```bash
npx serve .
```

The service worker needs HTTPS (or `localhost`).

## Publish with GitHub Pages

Settings > Pages > Deploy from a branch > `main` / root. The app is then available at `https://matiasperrone.github.io/time-zone-comparizon/`.
