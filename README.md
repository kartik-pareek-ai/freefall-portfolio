# Freefall — Kartik Pareek

A single-page portfolio told as one fall. Scrolling drives everything: two film frame-sequences play under your scroll, type flies past in 3D, and the story ends at a door you walk through to get in touch.

Built on the [freefall-portfolio](https://github.com/gireeshkumarreddy/freefall-portfolio-code) template by Gireesh Kumar Reddy, rebranded for Kartik Pareek — AI/ML Engineer & Creative Developer.

## Sections (in scroll order)

1. **Loader** — gold progress line while the first frames load
2. **The leap** — falling figure, 3D type, altitude readout
3. **Impact** — white flash, shake, boom
4. **The noise** — landing in a crowd of grey voices, ring of fire
5. **Rise** — R-I-S-E assembles out of depth
6. **Index** — film shrinks into floating project covers
7. **Selected work** — four case screens (Bhagola, Drashyam, Hinglish-LLM-Bench, Aura-AI)
8. **About & services** — manifesto, tech marquee, service rows
9. **The portal** — burning doorway, call to action
10. **Contact** — email, socials, live IST clock, "Fall again" rewind

## Run locally

```bash
python -m http.server 8000
```

Then open http://localhost:8000. Fonts (Google Fonts) and smooth scrolling (Lenis) load from CDNs.

## Stack

- Vanilla HTML/CSS/JS — no build step
- Canvas frame-sequencing (`assets/fall/`, `assets/portal/` — WebP sequences)
- Lenis smooth scroll, custom cursor, film-grain overlay, WebAudio sound design
- `showcase/` — scripts used to record the original showcase video
