# Matchday Control — V2

A static black-and-orange matchday dashboard for GitHub Pages.

## V2 features
- Four live countdowns: Arrive on Site (KO - 6h), Posts (KO - 4h), Ref Test (KO - 2h), Kick-Off.
- Match date and 24-hour KO editor.
- Grey borders normally, orange at 30 minutes or less, red at 15 minutes or less; completed milestones turn muted grey.
- Premier League and EFL Championship scores only; other competitions are filtered out.
- Live football score list, search, match-state filters, manual refresh and 60-second auto-refresh.
- Pin one match; it is promoted into a separate pinned section at the top and remembered in LocalStorage.
- Responsive layout, full-screen mode, no backend or build step.

## Free scores
V2 uses the public SportScore football widget endpoint:
`https://sportscore.com/api/widget/matches/?sport=football&limit=50`

SportScore advertises a free no-key JSON API, CORS access and approximately 10,000 requests per 24 hours per IP, in exchange for a visible Powered by SportScore link. The dashboard includes that attribution link. Check SportScore's current documentation and terms before relying on it operationally.

Important: the feed is a third-party service. Competition coverage, match fields, limits and availability are controlled by SportScore and can change. This client normalizes common response field names and filters competition names to the English Premier League and EFL Championship; if the provider changes its schema or competition labels, update `normalize()`, `extract()` and `isTargetCompetition()` in `index.html`. A static GitHub Pages site cannot hide API keys, so this version intentionally uses a no-key source.

## Deploy on GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` and `README.md` to the repository root.
3. Go to **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/(root)`, then Save.
5. Open the published Pages URL.

## Local preview
Open `index.html` in a modern browser. Browser network rules or the provider's CORS policy may affect local file previews; test via GitHub Pages for the real hosted behaviour.

## Persistence
KO date/time and pinned match are saved in the browser's LocalStorage on that device/browser. They do not automatically sync between devices.
