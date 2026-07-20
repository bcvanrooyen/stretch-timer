# Stretch Timer

A simple mobile-friendly stretch timer. Static site — no build step, no dependencies.

## Features

- **Hold timer** — custom seconds per stretch, with a rising "go" tone
- **Rest timer** — custom seconds between stretches, with a falling "relax" tone (set to 0 to skip rests)
- **Sets** — choose a number of repeats, or switch on **Loop forever**
- **Sounds** — countdown ticks in the last 3 seconds and distinct tones for each phase change (generated with the Web Audio API, no audio files)
- **3-second "Get Ready" lead-in** before the first stretch
- **Screen wake lock** — your phone won't sleep while the timer runs
- Settings saved automatically on your device (localStorage)
- Installable to your phone home screen (PWA manifest)

## Run locally

Just open `index.html` in a browser, or serve the folder:

```sh
npx serve .
```

## Deploy

Hosted on [Vercel](https://vercel.com) — import this GitHub repo as a new project and deploy with default settings (no framework, no build command).
