# Beescipline

Landing page for Beescipline — a habit tracker built on daily streaks.
Bees + discipline: worker bees keep the same list every day, and so does the app.

One static page, no build step.

- `index.html` — the whole site: markup, CSS and JavaScript in one file
- `generative/` — the Comb Drift generative hero: its algorithmic philosophy and a seed explorer
- `share.jpg` — the social card

Three libraries load from a CDN: Three.js and GSAP ScrollTrigger (the pinned
honeycomb scroll scene). Everything else is hand-written and inline.

## Run it

Any static server:

    python -m http.server 8777

## Deploy

Vercel, as a static site. No framework, no build command, output is the repo root.
