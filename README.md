# Pondway

A small, calm pond to wander around in, drawn entirely in ASCII. Pick a frog, a tadpole or a catfish, hop between lily pads, chase sparks, and watch the day turn to night.

The whole game is one HTML file with no dependencies and no build step.

**[Play it in your browser](https://graham-ince.github.io/pondway/pondway.html)**

![Leaper the green frog sitting on a lily pad at the edge of the pond](docs/screenshot.png)

## Quick start

Paste one of these into a terminal. It downloads the game and opens it in your default browser.

macOS:

```bash
curl -fsSL https://raw.githubusercontent.com/Graham-Ince/pondway/main/pondway.html -o pondway.html && open pondway.html
```

Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/Graham-Ince/pondway/main/pondway.html -o pondway.html && xdg-open pondway.html
```

Windows (PowerShell):

```powershell
curl.exe -fsSL https://raw.githubusercontent.com/Graham-Ince/pondway/main/pondway.html -o pondway.html; start pondway.html
```

After the first download the game works offline. Open `pondway.html` again any time.

## Controls

| Key | Action |
|---|---|
| `W` `A` `S` `D` or arrow keys | Move |
| `F` | Toggle mouse steering: your character follows the cursor |
| Click | Hop toward the cursor (with mouse steering on) |
| `Space` | Hop, leap or splash |
| Scroll, `+` / `-` | Zoom in and out |
| `M` | Toggle the full-pond map view |
| `0` | Reset zoom |
| `R` | Start or stop the rain |
| `N` | Sound on or off |
| `Esc` | Back to character select |
| `` ` `` (backtick) | Open or close the dev tools |

On the character select screen, use the left and right arrows (or `A` / `D`) and press `Enter` or `Space`, or press `1` to `4` to pick directly.

On a phone or tablet the game shows a joystick and buttons instead. Tap a character to select it, then tap again to start.

## Characters

| Name | Kind | How it gets around |
|---|---|---|
| Leaper | Green frog | Walks the shore and lily pads, and leaps across open water. |
| Hopper | Tree frog | Slower, but wades through the shallows as well as the shore and pads. |
| Tad | Tadpole | The quickest swimmer. `Space` leaps up out of the water. |
| Big Fish | Catfish | Glides through the deep middle of the pond. `Space` breaches in a great leap. |

## What's in the pond

- Endless ponds. Glowing pink portals sit where the river leaves the pond (east and west, plus north or south when a side stream exists). Step into one to reach a new, randomly shaped pond. The minimap marks portals with a pink O. Every way back leads to the same pond you left. The top right shows where you are relative to home, and the footer counts ponds visited.
- Sparks to collect. Find them all and the pond glows before a new set appears.
- A day and night cycle.
- Rain that comes and goes on its own, or on demand with `R`.
- Ambient sound, generated in the browser.
- Fish, flies and other critters going about their business.
- A minimap and smooth zoom, from close-up to the whole pond.

Mouse steering and sound settings are remembered between visits.

There's no score to beat and no way to lose.

## Dev tools

Press `` ` `` (backtick) during play to open a small panel in the top right:

- **Walk anywhere** lets any character cross water, rocks and trees.
- **Move speed** runs from 1x to 6x.
- **Time** jumps straight to day, dusk or night.
- **Next pond** travels west, north, south or east without finding a portal.
- **Shift+click** the map to teleport there (to the nearest spot your character can stand, unless walk anywhere is on).

## Development

```bash
git clone https://github.com/Graham-Ince/pondway.git
```

Everything lives in `pondway.html`: markup, styles and script. Open the file in a browser, edit it, and refresh. No server is needed.
