# Afterglow — Release Page

A one-page release site for "Afterglow", a fictional new single by the fictional
artist Nova Rae. Built as the "Release page" option of The Moon Devs Studio Tool
challenge.

Live demo: **https://rohanthakur0410-art.github.io/moondevs-release-page/**

## What it does

- Hero with generated cover art (SVG, no external images)
- Working audio player: play/pause, seekable progress bar, time display.
  The 30-second preview track was synthesized for this demo (see below).
- "Listen everywhere" platform cards (Spotify, YouTube Music, Apple Music, SoundCloud)
- Full credits section
- Responsive layout, scroll-reveal animations, respects `prefers-reduced-motion`

## Run it

No build step. Any static server works:

```bash
cd moondevs-release-page
python3 -m http.server 8080
# open http://localhost:8080
```

Or just open `index.html` in a browser.

## Stack

Plain HTML, CSS and JavaScript. No frameworks, no dependencies.
Fonts: Syne + Inter via Google Fonts (page works without them too).

## How the assets were made

- `assets/cover.svg` — hand-written SVG (rendered to `cover.png` for the page): gradient sky, ringed moon, wordmark.
- `assets/afterglow-preview.mp3` — a 30-second ambient synth loop generated with
  ffmpeg (layered detuned sines, slow filter sweep, fade in/out).

## What I'd add next

- Real streaming URLs once the release is live (links currently go to platform search)
- A short film / trailer embed variant of the hero
- Pre-save button wired to a mailing list
- Light theme toggle
