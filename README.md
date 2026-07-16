# SUHAIB.OS

An immersive, systems-lab-style portfolio for **Muhammad Suhaib** — BSCS student (University of the Punjab) and aspiring cloud engineer.

Built as a single static HTML file — no build step, no npm install required. Three.js and GSAP are loaded via CDN at runtime.

## Features
- Cinematic boot sequence on load
- Live Three.js "Tron grid" background that reacts to cursor, scroll velocity, theme, and time of day
- Real-time weather sync (Open-Meteo API, geolocation-based) with a rain overlay
- 3D "Project Galaxy" — scroll-driven flythrough of project planets (click to open details)
- Command palette (⌘K / Ctrl+K) for fast navigation
- Scripted AI assistant ("Ask Suhaib-Bot") answering real questions about skills/projects/education
- Achievement system with toast notifications
- Cursor-following robot companion
- Dark/light theme toggle, sound effects (mutable), fully responsive

## Deploy on Vercel

1. Push this folder to a GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Framework preset: **Other** (or "Static"). No build command, no install command needed — Vercel will just serve `index.html`.
4. Click **Deploy**.

That's it — no environment variables, no backend, nothing to configure.

## Local preview
Just open `index.html` in a browser, or run any static server, e.g.:
```
npx serve .
```

## Notes
- The AI assistant is a scripted knowledge-base router, not a live LLM — this keeps the site free, fast, and safe to host publicly with zero API keys.
- Weather/geolocation features require the visitor to grant location permission; the site falls back gracefully to time-of-day-only visuals if denied.
