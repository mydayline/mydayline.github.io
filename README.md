# DAYLINE website

The marketing page for **DAYLINE: Visualize Your Day**, an offline-first Android day planner built around an interactive 24-hour timeline.

**Live site:** https://mydayline.github.io

## About DAYLINE

DAYLINE shows a whole day as one continuous timeline: what you are doing now, what comes next, and how much time is still open. It runs entirely on the phone, with no account and no network access.

- Interactive 24-hour timeline with three zoom levels, a live "now" line, sleep shading and free-time labels
- Activities with categories, colours, reminders and repeats (daily, weekly, weekdays, weekends, custom days, monthly)
- Quick add from plain text, for example `Gym tomorrow at 7 AM for 1 hour`
- Habits, focus timer, and day, week and month insights from your own data
- Read-only device calendar import, JSON export and import
- Android 8.0 and up

The Android app is built with Kotlin, Jetpack Compose, Material 3, Hilt, Room, DataStore and WorkManager.

## About this repository

This repository holds the static website only. It is a single self-contained HTML page with inline CSS and JavaScript. There is no build step and no framework.

```
.
├── index.html   # the whole site
└── README.md
```

The page contains:

- a hero with an interactive sample timeline (zoom levels, selectable blocks, live now line)
- a before and after comparison of the overview screen
- feature overview, quick-add examples and a fact ledger
- a build status log and install instructions

Fonts (Outfit, DM Sans, Cormorant Garamond) load from Google Fonts. The page follows the visitor's light or dark colour scheme.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

This repository is named `mydayline.github.io`, so GitHub Pages serves it as a user site.

1. Push `index.html` to the default branch.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the default branch and the `/ (root)` folder, then save.
4. The site appears at https://mydayline.github.io within a few minutes.

## Editing the content

- **Text and sections:** edit the HTML in `index.html`.
- **Colours:** change the CSS variables at the top of the `<style>` block. The dark palette is defined by a second set of the same variables.
- **Sample timeline:** edit the `acts` array in the script at the bottom of the page. Times are minutes from midnight.
- **Install section:** once a debug or release APK is hosted somewhere (for example a GitHub Release), add its link to the buttons in the "Get the app" section.

## Accuracy notes

The page is written to match what has actually been verified:

- The core logic module compiled and passed 62 unit tests.
- A debug APK has been built. App unit tests, database tests, UI tests and real-device testing are still pending.
- The figures in the before and after section are sample figures for illustration, not measured results.
- The timeline on the page is a sample schedule; only the "now" line follows the visitor's clock.

Update these statements as the app's status changes.

## Accessibility

Skip link, keyboard-focusable controls with visible focus, text labels on every timeline block (not colour alone), and reduced-motion support.

## Licence

No licence has been added yet. Add a `LICENSE` file to state how the site content may be used.
