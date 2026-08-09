# SWWAPS brand guide

Logo, colour, and typography for **Southwestern Washington Paddling Sports** — a nonprofit and home of the Calapya Dragon Boat Team.

This repo is both the asset store and the guide. It's plain static HTML/CSS with no build step, published with GitHub Pages.

## Using it

Open the published guide, or grab files straight from `assets/`:

```
assets/
  svg/      the paddle mark — source vector
  png/      the paddle mark, rendered from vector at 4× and resampled down
  lockup/   mark + wordmark together, wordmark converted to outlines
```

**Reach for SVG first.** Use PNG only where SVG isn't accepted (GitHub avatars, some print shops, older social tools).

| Need | File |
|---|---|
| GitHub org/repo avatar | `assets/png/paddle-salmon-on-fir-460.png` |
| Apple touch icon | `assets/png/paddle-salmon-on-fir-180.png` |
| Favicon | `assets/png/paddle-salmon-on-fir-32.png` (and `-16`) |
| Anything print or large | `assets/svg/paddle-salmon-on-fir.svg` |
| Printer, embroiderer, sponsor banner | `assets/lockup/lockup-horizontal.svg` |

## Lockups

Mark and wordmark as one file. The wordmark is **converted to outlines**, so these
render identically anywhere with no font to install or licence — hand them straight
to a print shop.

| File | Use |
|---|---|
| `lockup-horizontal` | Default, wherever there's width |
| `lockup-stacked` | Narrow or square spaces |
| `lockup-*-reverse` | On fir or any dark background |
| `lockup-horizontal-mono-fir` | Single-ink: embroidery, screen print, stamps |

Need PNG or PDF? Open the SVG in a browser and print to PDF, or export from any
design tool. Ask for vector whenever a printer will take it.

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
