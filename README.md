# The Missing Piece · demo

A clickable demo of a mentoring app for The Missing Piece (TMP), built by Technically Enabled.

- **Live at:** https://tmp.thebiggercanvas.com (GitHub Pages, set by `CNAME`).
- **What's in this file is sample data.** Every person, message and number in it is made up. Nothing typed into the demo leaves the visitor's own browser.
- **One file:** `index.html` holds the whole app. It is built from the source in Technically Enabled's workspace; don't edit it by hand.
- **One sign-in screen for everyone:** Google sign-in through Technically Enabled's Firebase project (`technically-enabled`), with The Missing Piece logo and animation. Any Google account opens the sample demo.
- **Sample roles:** after sign-in, the five sample roles (mentee, mentor, family, workshop partner, staff) open with a tap.
- **Executive view** (openings, funders, action log): opens only for the approved account. Its data is not in this repo or in the page. It sits in the database (`tmp_exec/funding`), and the database's own rules decide who can read it. The developer view opens for the same account.
- **Changed dates** in the Executive view save in the browser that makes them.
- **Kept out of search engines** (`robots.txt` and a `noindex` tag).

## Never commit

This repo is public. Never add real participants' names, contacts, messages, forms, exports or keys. `.gitignore` blocks common data and secret files (spreadsheets, CSV, JSON, databases, `.env`), but it is a safety net, not the protection. When the app holds real data, that data lives in a database with its own sign-in and access rules checked on the server, never in this repo or in the page.

## Setup steps (once)

1. Repo Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`. As of Dec 23, 2026 it is still set to the `paused` branch, which holds a copy of `index.html` from `main`; update both, or switch the setting to `main`.
2. Custom domain `tmp.thebiggercanvas.com`, then tick Enforce HTTPS once it is offered.
3. DNS for thebiggercanvas.com: a `CNAME` record, host `tmp`, value `mallythearchitect.github.io`.
4. Firebase console → `technically-enabled` → Authentication → Settings → Authorized domains → add `tmp.thebiggercanvas.com`.

## Versions

- v0.4.0 (Dec 23, 2026): One Google sign-in screen for everyone, on Technically Enabled's Firebase. Executive view added, open to the approved account only.
- v0.3.0 (Dec 23, 2026): Executive view built and tested as a private copy. Not published.
- v0.2.0 (Dec 16, 2026): Round 2. Hosted version, Google sign-in for the developer view, dropdown multi-selects, icons and month colors.
- v0.1.0 (Dec 16, 2026): Round 1 prototype.
