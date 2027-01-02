# Google Play Developer Icon Options

Pure-SVG **Google Play Developer Icon** options (`512×512`) for **Liquid Labs Inc.**, using the exact decoded 15-triangle **"M"** logo mark with **no redundant text** inside the circular crop.

## Why These Exist

- The previous developer icon squeezed `"Liquid Labs"` beneath the logo mark inside a flat white circle right beside the large **"Liquid Labs Inc."** heading on Google Play.
- Removing the text and giving the pure-vector **"M"** emblem generous padding makes it cleaner and easier to recognize at both desktop and mobile sizes.

## Options

> Selected for Google Play: **#4 (`04-crisp-light`)**.

| # | Option | Style | SVG Master | PNG (512×512, RGB) | Size |
|---|---|---|---|---|---|
| 1 | **Horizon Navy** | Twilight navy gradient, subtle horizon arcs & stars matching `03-lowpoly-horizon` | `01-horizon-navy.svg` | `01-horizon-navy.png` | 145 KB |
| 2 | **Blueprint Dark** | Cyanotype drafting grid & compass ring matching `02-geometric-blueprint` | `02-blueprint-dark.svg` | `02-blueprint-dark.png` | 143 KB |
| 3 | **Prism Ring** | Dark indigo mark framed by a subtle gradient halo ring | `03-prism-ring.svg` | `03-prism-ring.png` | 119 KB |
| 4 | **Crisp Light** | Clean light-mode update with soft elevation and subtle hairline ring | `04-crisp-light.svg` | `04-crisp-light.png` | 80 KB |

All PNGs are `512×512`, 24-bit RGB (no transparency), and well under Google Play's 1 MB developer icon limit.

## Previewing

Open `preview.html` in a browser to compare all four options as a **square**, **circle**, and **Google Play header row** directly beneath the updated `03-lowpoly-horizon` desktop crop.

## Re-rendering From SVG

```sh
NAME="04-crisp-light"
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"

"$CHROME" --headless=new --disable-gpu --no-sandbox --hide-scrollbars \
  --force-device-scale-factor=1 --window-size=512,512 \
  --screenshot="${NAME}-raw.png" "file://$(pwd)/${NAME}.svg"

ffmpeg -y -i "${NAME}-raw.png" -vf "format=rgb24" -compression_level 9 "${NAME}.png"
rm -f "${NAME}-raw.png"
```
