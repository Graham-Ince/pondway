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
| `1` to `4`, or `C` | Swap to another animal (`C` cycles) |
| Scroll, `+` / `-` | Zoom in and out |
| `M` | Toggle the full-pond map view |
| `0` | Reset zoom |
| `R` | Start or stop the rain |
| `N` | Sound on or off |
| `Esc` | Back to character select |
| `` ` `` (backtick) | Open or close the dev tools |

On the character select screen, use the left and right arrows (or `A` / `D`) and press `Enter` or `Space`, or press `1` to `4` to pick directly.

On a phone or tablet the game shows a joystick and buttons instead, including a swap button. Tap a character to select it, then tap again to start.

## Characters

| Name | Kind | How it gets around |
|---|---|---|
| Leaper | Green frog | Fastest on land. Walks the shore and lily pads, and leaps over water and rocks. |
| Hopper | Tree frog | Slow, but climbs over rocks and trees and wades through the shallows. |
| Tad | Tadpole | The fastest swimmer, in shallow or deep water, but it can't leave the water. |
| Big Fish | Catfish | Deep water only. `Space` breaches over sandbars and strips of land into the next deep pool. |

You can swap animals at any time. The new one appears at the nearest spot it can stand. Some areas can only be crossed by swapping: a catfish can't get through a meadow's shallow creek, and a frog can't cross a wide river.

## What's in the pond

- Endless areas. Glowing pink portals sit where the water leaves each area (east and west, plus north or south when a side stream exists). Step into one to reach a new, randomly generated area.
- Seven kinds of area, each with its own layout, colours and plants. Nearly half are mostly land:
  - **Pond**: one pond of any size, anywhere in the area, tilted and irregular, often with smaller pools nearby. (The home pond keeps its original shape.)
  - **River**: a wide braided river with islands and sandbars.
  - **Lake**: open deep water with wooded islands.
  - **Marsh**: scattered pools joined by reedy shallows.
  - **Meadow**: mostly land, with flowers, trees and a thin winding creek.
  - **Forest**: dense trees around a creek and a pool or two.
  - **Rocky**: a field of boulders that frogs climb over or leap between.
- Dead-end creeks branch off the main water in many areas.
- Every area can be crossed, though sometimes only by swapping animals.
- The minimap marks portals with a pink O. Every way back leads to the same area you left. The top right shows the area type and where you are relative to home, and the footer counts areas visited.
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
