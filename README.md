# PURSUE Release Terminal

PURSUE Release Terminal is a static web app for browsing the WAR UFO/UAP release catalog. It turns the release inventory into a searchable, filterable file terminal with generated descriptive filenames, preview text, source metadata, image previews, and embedded DVIDS video players.

The app is intentionally static. It has no backend, package manager, database, or tracking code. Open `index.html` directly or serve the folder from any static host.

At runtime, the app starts from the bundled `data/releases.js` snapshot, then checks the official WAR.gov PURSUE CSV and [a public mirror of that CSV](https://github.com/abigailhaddad/ufo-releases). It displays the newest available catalog, its source, and the date of the latest indexed release. The bundled snapshot remains usable when both feeds are unavailable or behind it.

## What the App Does

- Includes 521 PURSUE records from Releases 01–08 in the bundled snapshot.
- Checks both feeds when the terminal opens so later releases can appear without a redeploy.
- Searches generated filenames, original filenames, agencies, dates, locations, tags, and preview text.
- Filters by agency, file type, release date, incident date, and incident location.
- Sorts by signal score, agency, location, incident date, generated filename, or file type.
- Provides a list view for the full release inventory.
- Provides an image gallery for image records with remote thumbnails and direct source links.
- Provides a video gallery for video records with embedded DVIDS players when a DVIDS video ID is available.
- Links each item back to its WAR media file or external source page.

## Screenshots

The `screenshots/` folder is included in the release so the main interface sections are visible from the repository without running the app.

| Section | Screenshot |
| --- | --- |
| Full release index and summary counters | [`screenshots/01-release-index.png`](screenshots/01-release-index.png) |
| Keyword search with highlighted matches | [`screenshots/02-keyword-search.png`](screenshots/02-keyword-search.png) |
| Metadata filters and active filter readout | [`screenshots/03-metadata-filters.png`](screenshots/03-metadata-filters.png) |
| Image gallery | [`screenshots/04-image-gallery.png`](screenshots/04-image-gallery.png) |
| Video gallery with embedded players | [`screenshots/05-video-gallery.png`](screenshots/05-video-gallery.png) |
| Responsive mobile layout | [`screenshots/06-mobile-layout.png`](screenshots/06-mobile-layout.png) |

## How to Use It

1. Open `index.html` in a browser.
2. Use **Keyword sweep** to search names, metadata, and preview text.
3. Use the agency and file type checkboxes for broad filtering.
4. Use the release date, incident date, and location menus for precise filtering.
5. Change **Sort vector** to reorder the visible records.
6. Switch between **File index**, **Image gallery**, and **Video gallery** using the view buttons in the toolbar.
7. Use **Download**, **Open file**, **Open DVIDS**, or **Open report** to inspect the original source item.
8. Use **Clear filters** to return to the complete release inventory.

## Running Locally

Direct file open:

```bash
open index.html
```

Local static server:

```bash
python3 -m http.server 8080
```

Then visit:

```text
http://localhost:8080
```

A local server is recommended when testing embedded video behavior or browser security edge cases, but the core app works as plain static files.

## Repository Contents

```text
.
├── index.html
├── app.js
├── styles.css
├── data/
│   └── releases.js
├── scripts/
│   └── build-release-data.mjs
└── screenshots/
    ├── 01-release-index.png
    ├── 02-keyword-search.png
    ├── 03-metadata-filters.png
    ├── 04-image-gallery.png
    ├── 05-video-gallery.png
    └── 06-mobile-layout.png
```

## Data Notes

The bundled data file is `data/releases.js`. The current snapshot was generated from the [December 11, 2026 copy of the WAR.gov CSV](https://github.com/abigailhaddad/ufo-releases/blob/4e9a21bd4d90443e9e4b0aea982c4ed3e7c51de0/data/uap-csv.csv), which covers releases through November 20. The catalog contains metadata and descriptions with links to source files.

Refresh the bundled snapshot with:

```bash
node scripts/build-release-data.mjs
```

The script fetches the live WAR.gov CSV and rewrites `data/releases.js`. For a repeatable local rebuild from a saved CSV, pass a source path:

```bash
node scripts/build-release-data.mjs --source=path/to/uap-data.csv
```

The app is a release browser and triage aid. It does not validate claims in the underlying government records or external source pages.

## Source

- WAR UFO/UAP release page: <https://www.war.gov/UFO/#release>
- WAR PURSUE CSV: <https://www.war.gov/Portals/1/Interactive/2026/UFO/uap-data.csv>
