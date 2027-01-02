# Google Play Store Banner Concepts

Pure-SVG **Google Play Developer Page Header** banner concepts (`4096×2304`, 16:9) created for **Liquid Labs Inc.**

## Why These Exist

- The existing developer banner (`../liquid-labs-banner-image.webp` / `.png`) is raster-only with minimal framing on a flat light-gray background.
- The existing header SVG (`../liquid-labs-site-logo-banner.svg`) is only partially vector—the **"LIQUID LABS"** wordmark is a `<path>`, while the faceted **"M"** mark is an embedded base64 PNG.
- These concepts recreate the **15-triangle "M" logo mark** as pure SVG `<polygon>` geometry decoded directly on its exact `10×3` grid from `../liquid-labs-logo-trans-big.png`, with zero embedded raster images. That lets you scale and re-export crisp assets for any target size (`4096×2304` Play Store header, `1200×630` Open Graph image, `1024×500` feature graphic, etc.).

## Google Play Spec

Target slot: **Developer page header image**

- **Dimensions:** `4096 × 2304` px (16:9)
- **Format:** JPEG or 24-bit PNG (**no transparency / alpha channel**)
- **File size:** Up to **2 MB**
- **Safe zone:** Edges crop responsively across phone, tablet, and desktop layouts. All core branding, title, and tagline elements stay inside the **center 70%** (15% inset on all sides).

## Concepts

> Planned selection for Google Play: **#3 (`03-lowpoly-horizon`)**.

| # | Concept | Description | SVG Master | Play Store Upload File | Size |
|---|---|---|---|---|---|
| 1 | **Prism Constellation** | Deep navy studio backdrop with subtle dot matrix, drifting triangle shards, and glowing mark | `01-prism-constellation.svg` (50 KB) | `01-prism-constellation.jpg` (RGB JPEG) | 356 KB |
| 2 | **Geometric Blueprint** | Technical drafting grid, compass rings, device wireframes, and Oshawa coordinates | `02-geometric-blueprint.svg` (24 KB), `02-geometric-blueprint-light.svg` (24 KB) | `02-geometric-blueprint.jpg` (RGB JPEG) | 656 KB |
| 3 | **Low-Poly Horizon** | Twilight sky with layered faceted mountain ridges echoing the M mark, plus a subtle translucent scrim pill for tagline contrast | `03-lowpoly-horizon.svg` (41 KB) | `03-lowpoly-horizon.png` (24-bit RGB PNG) | 1.6 MB |
| 4 | **Ecosystem Halo** | Frosted center card with orbiting evergreen category tiles (`WEATHER`, `AI & CODE`, `UTILITIES`, `E-INK`, `LEARNING`, `DEVICES`) | `04-ecosystem-halo.svg` (12 KB) | `04-ecosystem-halo.jpg` (RGB JPEG) | 359 KB |

Concepts #1, #2, and #4 are exported as high-quality RGB JPEGs because smooth 4K gradients pushed their lossless PNGs over Google Play's 2 MB limit. Concept #3 stays under 2 MB as a 24-bit RGB PNG.

These concept masters are kept separate from `index.html` and `../liquid-labs-banner-image.*`. Optimized `1360×765` (2× Retina for `max-width: 680px`) dark and light exports of **#2 Geometric Blueprint** live in `../liquid-labs-banner-blueprint-{dark,light}.{webp,jpg}` (`~39–42 KB` WebP) and are used via `<picture media="(prefers-color-scheme: dark)">` on the 19 Android and web project subpages.

## Previewing

Open `preview.html` in a browser to compare all four SVG masters side by side. Use the **Show 15% safe-zone overlay (center 70%)** checkbox to verify edge-crop safety.

## Re-rendering From SVG

To export a fresh opaque `4096×2304` raster using headless Chrome and `ffmpeg` (macOS):

```sh
NAME="03-lowpoly-horizon"
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"

"$CHROME" --headless=new --disable-gpu --no-sandbox --hide-scrollbars \
  --force-device-scale-factor=1 --window-size=4096,2304 \
  --screenshot="${NAME}-raw.png" "file://$(pwd)/${NAME}.svg"

# 24-bit RGB PNG (no alpha)
ffmpeg -y -i "${NAME}-raw.png" -vf "format=rgb24" -compression_level 9 "${NAME}.png"
rm -f "${NAME}-raw.png"

# Optional: if the PNG exceeds 2 MB, export a high-quality JPEG instead
ffmpeg -y -i "${NAME}.png" -q:v 2 "${NAME}.jpg"
```

### Font Note

The SVGs currently use system font stacks (`'Avenir Next', 'Poppins', 'Inter', 'Helvetica Neue', Arial, sans-serif`, plus `'SF Mono', 'Menlo', 'Monaco', monospace` in #2). The included 4K exports were rendered on macOS with `Avenir Next`. If you want pixel-identical rendering of an SVG master on Linux or Windows CI, convert the `<text>` elements to `<path>` outlines before shipping it as a final standalone SVG.
