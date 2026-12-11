# Kanteen website

Static site, no build step.

- `index.html` sends visitors to the right version (phones go to mobile, everything else to desktop). Add `?view=desktop` or `?view=mobile` to force one.
- `desktop.html` (also at `/desktop`) and `mobile.html` (also at `/mobile`) are the two layouts.
- CSS is inlined in each HTML file; only the font lives in `assets/fonts` (optional, system fonts are the fallback).

## Deploy
1. Push this folder to a GitHub repo.
2. In Vercel: Add New → Project → import the repo. Framework preset: **Other**. No build command, no output directory.
3. Deploy.

Placeholders to fill in: `[YOUR EMAIL]` and `[YOUR FACEBOOK PAGE]` in the contact line of both HTML files, and the real App Store / Google Play links (currently `#join`).
