# eos-site

Public landing page for **Eos** — served via GitHub Pages at
<https://angadsahni93.github.io/eos-site/>.

This repo is deliberately **public** and contains only the static public face of
the project (currently a "Coming soon" splash). The application code lives in a
separate **private** repo (`eos-chatbot`).

## Contents
- `index.html` — the coming-soon splash (Eos logo background, staged fade-in).
- `eos-sunrise.svg` — the logo (vector, crisp at any size).
- `.nojekyll` — tells GitHub Pages to serve the files as-is (no Jekyll build).

## Deploy
GitHub Pages → **Deploy from a branch** → `main` / `/ (root)`.
No build step; GitHub serves `index.html` directly.
