# ai.sharmajai.com — Generative AI projects hub

Static site (GitHub Pages, no build step) showing my five Generative AI final-term projects.
Every project gets **two options: Play/Try it, and Docs.**

```
index.html            hub page — renders the 5 cards from projects.json
projects.json         one entry per slot (1–5)
assets/hub.css        shared styles; link it from project pages
CNAME                 ai.sharmajai.com
campus-runner/        Project 1 — AI Campus Runner
  index.html          landing: Play / Docs
  play/               built game (Vite build with BASE_PATH=/campus-runner/play/)
  docs/index.html     student write-up + system design
```

## Adding a project (for other chats / projects 2–5)

1. Make a folder, e.g. `my-project/`, with:
   - `index.html` — landing page with two buttons: **Play** (`play/`) and **Docs** (`docs/`). Copy
     `campus-runner/index.html` as a template; it links `../assets/hub.css`.
   - `play/` — the built app. It must work from a sub-folder (for Vite: `BASE_PATH`/`base` = `/my-project/play/`).
   - `docs/index.html` — casual first-person write-up: goal, what I tried, what broke, what I did,
     system design + architecture diagram, testing, limitations.
2. In `projects.json`, edit the slot you are taking: set `title`, `summary`, `tags`, `href: "my-project/"`,
   `thumb` (optional image path) and `"status": "live"`.
3. Commit and push to `main`. GitHub Pages redeploys in about a minute.

Do not touch other projects' folders or `CNAME`.

## Updating AI Campus Runner

Source: `jai0812/ai-campus-runner` (private). From that repo:

```bash
BASE_PATH=/campus-runner/play/ VITE_INCLUDE_FACE=1 npx vite build --outDir <this repo>/campus-runner/play --emptyOutDir
```
