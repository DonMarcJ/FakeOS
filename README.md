# FakeOS 1.2 — The Personality Update

A completely unnecessary operating system, in your browser. Pixel-art desktop, draggable windows,
Notepad, Calculator, Terminal, My Files, Recycle Bin, Games, Camera, BYTE Chat, Achievements,
and BYTE, the robot companion.

Created by Donn / La Vida Cambius.

## Run locally
Open `index.html` in a browser. Camera and live chat topics need `https://` (or `localhost`).

## Host on GitHub Pages
1. Put `index.html` in the root of a repo.
2. Settings → Pages → Source: "Deploy from a branch" → `main` / `(root)` → Save.
3. Your site appears at `https://YOUR-USERNAME.github.io/REPO-NAME/` after a minute.

## Host on Cloudflare Pages
Connect the repo, framework preset "None", build command empty, output directory `/`.

## Notes
- Everything is one file: HTML, CSS and JavaScript. Data (notes, scores, settings, photos) stays in the browser.
- Fonts (Press Start 2P, VT323) load from Google Fonts; offline it falls back to system monospace.
- Live chat topics use Wikipedia and Hacker News when online.
