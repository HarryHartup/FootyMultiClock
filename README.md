# Matchday Control — V2

A static black-and-orange matchday dashboard for GitHub Pages.

## Features
- Four live countdowns: Arrive on Site (KO - 6h), Posts (KO - 4h), Ref Test (KO - 2h), Kick-Off.
- Match date and 24-hour kick-off editor.
- Grey borders normally, orange at 30 minutes or less, red at 15 minutes or less; completed milestones turn muted grey.
- Premier League and EFL Championship scores only.
- Live scores, scheduled fixtures and completed results returned by the two ESPN competition feeds.
- Search, match-state filters, manual refresh and 60-second auto-refresh.
- Pin one match; it is promoted into a separate pinned section and remembered in LocalStorage.
- Responsive layout and full-screen mode. No backend, build step, account or API key required.

## Score source
The dashboard fetches ESPN's public scoreboard JSON directly from the browser:
- Premier League: `https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/scoreboard`
- EFL Championship: `https://site.api.espn.com/apis/site/v2/sports/soccer/eng.2/scoreboard`

The two feeds are combined. ESPN's endpoints are undocumented and not guaranteed as a public developer service; ESPN may change or restrict them without notice. The dashboard refreshes every 60 seconds and displays an error if a feed cannot be reached. The feed returns the scoreboard events available for its current date; it is not a guaranteed historical results database or complete season archive.

## Deploy on GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` and `README.md` to the repository root.
3. Go to **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/(root)`, then Save.
5. Open the published Pages URL.

## Local preview
Open `index.html` in a modern browser. Browser network rules can affect local-file previews; test via GitHub Pages for the hosted behaviour.

## Persistence
Kick-off date/time and pinned match are saved in the browser's LocalStorage on that device/browser. They do not automatically sync between devices.
