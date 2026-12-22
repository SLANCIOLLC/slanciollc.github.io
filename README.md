# Molini Studio Demo Pages (slanciollc.github.io)

Owner: Slancio LLC / Molini Studio

This public repository hosts the Molini Studio private client and prospect demo pages and their privacy pages. GitHub Pages publishes it under the path prefix `/molini-demos/`, so every page is served at `https://slanciollc.github.io/molini-demos/<folder>/<file>`.

Several pages are loaded by private demo routes on `https://molinistudio.com/` (source repository: `SLANCIOLLC/funnel-insi-7941daf9`) or embedded in GoHighLevel pages. The Keswick and Rockfield loaders read their page code from `raw.githubusercontent.com` and `cdn.jsdelivr.net` at `SLANCIOLLC/slanciollc.github.io@main`.

## URL Stability Rules

1. Never rename this repository. A rename changes every `github.io`, raw and jsDelivr URL below.
2. Never rename the default branch `main`. The Keswick and Rockfield loaders reference `@main`.
3. Never rename, move or delete a client folder or file listed in the Live Pages table. Existing live paths are frozen even when they differ from current naming conventions.
4. Never edit or remove the staging step in `.github/workflows/pages.yml`. It creates the `/molini-demos/` prefix that every live demo URL depends on.
5. Every commit to `main` redeploys GitHub Pages. After each commit, re-check the Live Pages table and confirm every URL still returns HTTP 200.
6. Version history lives in Git commits, not in extra copies. Do not add new versioned files (`v2`, `v0.15`), "(1)" counters or backup copies.

## Folder Map

| Path | Contents |
| --- | --- |
| `.github/workflows/pages.yml` | Publishes the repository to GitHub Pages under `/molini-demos/` on every push to `main` |
| `.github/workflows/import-file.yml` | Manual workflow: imports a file from a URL after checking its SHA-256 |
| `.github/workflows/import-page-code.yml` | Manual workflow: imports the Custom Code block from a live GoHighLevel page after checking its SHA-256 |
| `README.md` | This document |
| `CHANGELOG.md` | Append-only record of changes to this repository |
| `.gitignore` | Keeps OS clutter, editor files, logs and environment files out of commits |
| `molini-monogram.svg` | Molini monogram used by the Flying Fox and Tiffin Farm landing pages |
| `barboursville/` | Barboursville demo and privacy page code, stored as `.txt` |
| `belties/` | Belties private demo and privacy page |
| `dancing-bear/` | Dancing Bear private demo and privacy page |
| `flying-fox/` | Flying Fox Vineyard private demo landing page |
| `goswiftpro/` | GoSwiftPro private demo, landing page and GoHighLevel loader, plus older landing copies |
| `jefferson/` | Jefferson demo and privacy page |
| `jerry-miller/` | Jerry Miller private demo landing page (Millie, virtual concierge) |
| `keswick/` | Keswick Vineyards demo and privacy page code, stored as `.txt` and loaded by molinistudio.com |
| `king-family/` | King Family demo and privacy page code, stored as `.txt` |
| `meander/` | Estate at Meander private demo (Mason, virtual concierge) and privacy page |
| `rockfield/` | Rockfield Manor demo and privacy page code, stored as `.txt` and loaded by molinistudio.com |
| `seven-lady-vineyards/` | 7 Lady Vineyards private demo (Vera, virtual concierge), its JavaScript loader, a photo asset and older versioned copies |
| `tiffin-farm/` | Tiffin Farm private demo landing page (Devon, virtual concierge) |

The `.txt` files in `barboursville/`, `keswick/`, `king-family/` and `rockfield/`, and `seven-lady-vineyards/demo.txt`, are page code read by loaders. They are intentionally stored as `.txt`. Do not rename them.

## Live Pages

Checked on 2026-12-22. Every URL below returned HTTP 200.

| Live URL | Serves | Loaded by |
| --- | --- | --- |
| https://slanciollc.github.io/molini-demos/meander/demo.html | Estate at Meander private demo | Iframe on https://molinistudio.com/demo-540-meander |
| https://slanciollc.github.io/molini-demos/meander/privacy.html | Meander privacy page | Link inside the Meander demo |
| https://slanciollc.github.io/molini-demos/dancing-bear/demo.html | Dancing Bear private demo | Iframe on https://molinistudio.com/demo-865-dancing-bear |
| https://slanciollc.github.io/molini-demos/dancing-bear/privacy.html | Dancing Bear privacy page | Link inside the Dancing Bear demo |
| https://slanciollc.github.io/molini-demos/belties/demo.html | Belties private demo | Iframe on https://molinistudio.com/demo-434-belties-906703 |
| https://slanciollc.github.io/molini-demos/belties/privacy.html | Belties privacy page | Link inside the Belties demo |
| https://slanciollc.github.io/molini-demos/seven-lady-vineyards/demo.html | 7 Lady Vineyards private demo | Iframe on https://molinistudio.com/demo-804-7-lady |
| https://slanciollc.github.io/molini-demos/seven-lady-vineyards/demo.txt | 7 Lady Vineyards JavaScript loader | Loader pages |
| https://slanciollc.github.io/molini-demos/seven-lady-vineyards/assets/brad-o-brien.jpg | Photo used by the 7 Lady demo | seven-lady-vineyards/demo.html and demo.txt |
| https://slanciollc.github.io/molini-demos/goswiftpro/demo.html | GoSwiftPro private demo | Iframe on https://molinistudio.com/demo-571-swiftpro |
| https://slanciollc.github.io/molini-demos/goswiftpro/landing.html | GoSwiftPro landing page | goswiftpro/ghl-loader.html, run by a GoHighLevel page |
| https://slanciollc.github.io/molini-demos/goswiftpro/ghl-loader.html | GoSwiftPro GoHighLevel loader | GoHighLevel page |
| https://slanciollc.github.io/molini-demos/jerry-miller/landing.html | Jerry Miller private demo | Iframe on https://molinistudio.com/demo-434-jmiller |
| https://slanciollc.github.io/molini-demos/tiffin-farm/landing.html | Tiffin Farm private demo | Iframe on https://molinistudio.com/demo-434-tiffinfarm |
| https://slanciollc.github.io/molini-demos/flying-fox/landing.html | Flying Fox Vineyard private demo | Direct link |
| https://slanciollc.github.io/molini-demos/molini-monogram.svg | Molini monogram image | flying-fox/landing.html and tiffin-farm/landing.html |
| https://slanciollc.github.io/molini-demos/jefferson/demo.html | Jefferson demo | Possibly pasted into a GoHighLevel page; treat as live |
| https://slanciollc.github.io/molini-demos/jefferson/privacy.html | Jefferson privacy page | Possibly linked from outside; treat as live |
| https://slanciollc.github.io/molini-demos/barboursville/demo.txt | Barboursville demo code | Possibly pasted into a GoHighLevel page; treat as live |
| https://slanciollc.github.io/molini-demos/barboursville/privacy.txt | Barboursville privacy code | Treat as live |
| https://slanciollc.github.io/molini-demos/king-family/demo.txt | King Family demo code | Possibly pasted into a GoHighLevel page; treat as live |
| https://slanciollc.github.io/molini-demos/king-family/privacy.txt | King Family privacy code | Treat as live |
| https://slanciollc.github.io/molini-demos/keswick/demo.txt | Keswick demo code | https://molinistudio.com/demos/keswick/index.html (via /demo-434-keswick), also from raw.githubusercontent.com and jsDelivr |
| https://slanciollc.github.io/molini-demos/keswick/privacy.txt | Keswick privacy code | https://molinistudio.com/demos/keswick/privacy.html, also from raw.githubusercontent.com and jsDelivr |
| https://slanciollc.github.io/molini-demos/rockfield/demo.txt | Rockfield demo code | https://molinistudio.com/demos/rockfield/index.html (via /demo-410-rockfield), also from raw.githubusercontent.com and jsDelivr |
| https://slanciollc.github.io/molini-demos/rockfield/privacy.txt | Rockfield privacy code | https://molinistudio.com/demos/rockfield/privacy.html, also from raw.githubusercontent.com and jsDelivr |

## Older Copies Kept In Place

These files are publicly reachable and may be referenced by name from a GoHighLevel page or a link Brad has sent. They stay in place until Brad confirms nothing loads them.

| Live URL | Note |
| --- | --- |
| https://slanciollc.github.io/molini-demos/goswiftpro/landing-v2.html | Older GoSwiftPro landing copy |
| https://slanciollc.github.io/molini-demos/goswiftpro/landing-v3.html | Older GoSwiftPro landing copy, identical to landing.html |
| https://slanciollc.github.io/molini-demos/seven-lady-vineyards/demo-v0.13.txt | Older 7 Lady demo copy |
| https://slanciollc.github.io/molini-demos/seven-lady-vineyards/demo-v0.14.txt | Older 7 Lady demo copy |
| https://slanciollc.github.io/molini-demos/seven-lady-vineyards/demo-v0.15.txt | Older 7 Lady demo copy |

## Branches

| Branch | Status |
| --- | --- |
| `main` | Default branch. The only branch GitHub Pages publishes. |
| `keswick-staff-testing` | Holds an unpublished Keswick staff demo (`keswick/demo-staff.txt`). Keep until Brad decides. |
| `claude/laughing-mendel-pv9v2c` | Older hosting test branch. Keep until Brad approves deletion. |
| `demo/7-lady-vera-widget` | Older 7 Lady branch. Keep until Brad approves deletion. |
| `demo/7-lady-vineyards-v0.12-2026-11-24` | Older 7 Lady branch. Keep until Brad approves deletion. |

## Update Workflow

1. Start from the current file on `main`.
2. Edit a copy, render it at desktop, tablet and mobile widths, and audit the change.
3. Get Brad's approval for the specific change before pushing.
4. Commit to `main` with a message naming each file and the change. Never force-push or rewrite history.
5. Wait for the "Publish Pages under /molini-demos/" workflow to finish, then confirm every URL in the Live Pages table returns HTTP 200 and the changed page shows the new content.
6. If the page is embedded in a GoHighLevel step that holds a pasted copy rather than a loader, the paste must be updated and published separately.
7. Append a dated line to `CHANGELOG.md`.
