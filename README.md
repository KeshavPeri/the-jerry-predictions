# The Jerry Predictions

A season-long football prediction game for four friends in different cities. Each of us predicts the 2026/27 Premier League table, the cup winners and the season awards, locks the entry, and only then gets to see everyone else's calls. At the end of the season the app scores it.

![The Jerry Predictions](docs/media/jerry-hero.png)

*Screenshots use sample predictions.* Used by me and three friends for the 2026/27 season.

## What it does

- One shared link and four fixed profiles. No accounts or passwords.
- Predict the full league table by dragging clubs into order, pick winners for five cups, and answer ten season questions such as Golden Boot, Player of the Season and the first manager to leave.
- Drafts save automatically and carry across devices.
- Lock your entry when you're ready. A partial entry can be locked; a blank one cannot.
- Nobody sees another person's predictions until both of you have locked, so nobody can copy.
- The scoring rules are shown before you lock, so everyone knows what counts.

## How it works

A React single-page app on GitHub Pages, backed by Supabase. The browser only ever holds the public, browser-safe key; the database's own permissions decide what each profile may read and change, including the "no peeking until you've locked" rule. The list of clubs, players and managers to choose from is bundled with the app.

## How I built it

This was the first app built by my [Codex App Factory](https://github.com/KeshavPeri/codex-app-factory), the Codex version of my agent pipeline. I wrote the product brief and the backlog; Codex agents acting as product manager, builder and QA turned each issue into a tested pull request, and I merged by hand. It was built to a fixed launch date so the four of us could lock in before the season's first deadline.

## Tech

React, TypeScript, Vite · Supabase (Postgres, row-level security) · GitHub Actions and GitHub Pages · Codex agents.

---

## For developers

### Local development

1. Install dependencies with `npm ci`.
2. Start the app with `npm run dev`.
3. Run the release checks with `npm test`, `npm run lint`, `npm run typecheck`, and `npm run build`.

The product specification is in `docs/product-brief.md`. The ordered factory queue is in `docs/feature-backlog.md`.

### Configuration boundary

Only browser-safe Supabase values may use the `VITE_` prefix. Never place a service-role key or other secret in this repository or its GitHub Pages configuration.

Copy `.env.example` to `.env.local` for local development and provide the real project URL and browser-safe publishable key. Missing configuration produces an explicit setup state; production runtime never substitutes local fixtures. Owner-controlled database setup and permissions are documented in [`docs/supabase-setup.md`](docs/supabase-setup.md).

The production build uses Vite's `/the-jerry-predictions/` base path for GitHub Pages. The app is a single-page shell with no nested URL routes, so refreshes stay at the repository root while generated assets retain subpath-safe URLs.
