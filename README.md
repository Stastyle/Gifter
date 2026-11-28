# Payback: website

The public website for **Payback**, a Hebrew Android app for keeping track of gift money
at events: what you gave at each wedding or celebration, and what guests gave at yours.

**[Open the site](https://stastyle.github.io/Gifter/)**

This repository holds only the static pages. The app's source code is not here.
The repository is named Gifter; the app itself is called Payback.

## Pages

| File | What it is |
|---|---|
| `index.html` | Landing page (Hebrew, RTL): what the app does and a download call to action |
| `privacy.html` | Privacy policy |
| `terms_of_service.html` | Terms of service |
| `delete_account.html` | Account deletion request page (Hebrew) |

The privacy policy, terms and account deletion pages are the public URLs that an app
store listing needs.

## What the app does

As described on the landing page:

- Record every gift you gave: to whom, how much, at which event.
- Manage your own events and the gifts received from guests.
- Import guest lists from Google Sheets.
- Search and filter by name, event type or date range.
- Data is stored on the device and backed up to the user's own Google Drive.
- Works offline and syncs when a connection is available.

## Working on the site

There is no build step. The pages are plain HTML that load Tailwind CSS and Google Fonts
from a CDN. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

The site is published with GitHub Pages from the `main` branch.
