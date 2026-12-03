# Austins Bridge

A mobile-first, single-page view of the River Dart water level at Austins Bridge
(Environment Agency station 46122), built with Chart.js.

## Data

On launch and on **Refresh** the page fetches the last 30 days from two Environment Agency feeds:

- **Real-time flood monitoring:** `flood-monitoring/id/measures/46122-level-stage-i-15_min-m/readings`
- **Hydrology (15-minute level):** `hydrology/id/measures/fd8ea26c-8052-48c5-a1bb-bbd5ebbbb3d3-level-i-900-m-qualified/readings`

Readings are merged by timestamp. Hydrology is the base record, and the flood feed supplies
anything newer than Hydrology's latest reading (and fills timestamps Hydrology lacks). Data is kept to
a rolling 30-day window.

Readings are cached in the browser's `localStorage`, so the chart appears immediately on launch.
Each refresh then requests only readings from 6 hours before the newest cached one (the overlap
picks up late or revised readings). Each feed is re-downloaded in full once a week so that older
gaps the EA fills in later are picked up too. Missing 15-minute readings are drawn as breaks in
the line. Times are shown in UK local time (GMT/BST).

Contains Environment Agency data licensed under the
[Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

## Deploy to GitHub Pages

1. Push this repository to GitHub.
2. In **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. The site appears at `https://<user>.github.io/<repo>/`.

There is no build step. Both EA APIs send `Access-Control-Allow-Origin: *`, so the page calls them
directly from the browser.

To run locally: `python3 -m http.server` and open http://localhost:8000.
