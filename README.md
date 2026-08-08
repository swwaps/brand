# SWWAPS brand guide

Logo, colour, and typography for **Southwestern Washington Paddling Sports** — a nonprofit and home of the Calapya Dragon Boat Team.

This repo is both the asset store and the guide. It's plain static HTML/CSS with no build step, published with GitHub Pages.

## Using it

Open the published guide, or grab files straight from `assets/`:

```
assets/
  svg/   source vector — use this wherever the medium allows
  png/   rendered from vector at 4× and resampled down
```

**Reach for SVG first.** Use PNG only where SVG isn't accepted (GitHub avatars, some print shops, older social tools).

| Need | File |
|---|---|
| GitHub org/repo avatar | `assets/png/paddle-salmon-on-fir-460.png` |
| Apple touch icon | `assets/png/paddle-salmon-on-fir-180.png` |
| Favicon | `assets/png/paddle-salmon-on-fir-32.png` (and `-16`) |
| Anything print or large | `assets/svg/paddle-salmon-on-fir.svg` |

## Colourways

| File | Colours |
|---|---|
| `paddle-salmon-on-fir` | Salmon `#E5674A` on fir `#24462F` — **the primary** |
| `paddle-fog-on-basalt` | Fog `#EEF1EA` on basalt `#32424B` |
| `paddle-fir-on-fog` | Fir on fog `#E9EDE4` |
| `paddle-fir-on-salmon` | Fir on salmon |
| `paddle-cedar-alder` | Alder gold `#E8C87E` on cedar `#54341F` |
| `paddle-glyph-salmon` / `paddle-glyph-fir` | Paddle alone, transparent background |

Tiles are full-bleed 512×512 squares with square corners — round or mask them where they're used. The paddle is inset far enough to survive a circular crop.

## The short version of the rules

- Clear space around the mark of at least half its width
- Never recolour, stretch, rotate, or add effects
- Don't set it below 24px — the blade stops reading
- Fir and fog do the work; salmon is an accent, not a background
- Alder gold only on dark green

## Fonts

Both free on Google Fonts:

- **Bricolage Grotesque** — display, weights 700/800
- **Public Sans** — body and UI, weights 400/500/600/700

## Local preview

No build step. Open `index.html`, or:

```bash
python3 -m http.server 8080
```

## Related

- [swwaps.net](https://swwaps.net) — the public site, which these tokens come from
