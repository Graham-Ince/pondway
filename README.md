# Pondway

<p align="center"><img src="docs/logo.gif" alt="The Pondway title in shifting rainbow ASCII letters" width="720"></p>

A calm, endless world to explore, drawn entirely in ASCII. Start at the home pond as a frog, a tadpole or a catfish, step through the pink portals, and wander through rivers, lakes, marshes, meadows, forests and boulder fields. Every area is generated on the fly. Swap animals whenever the terrain calls for it.

The whole game is one HTML file with no dependencies and no build step.

**[Play it in your browser](https://graham-ince.github.io/pondway/)**

<p align="center"><img src="docs/explore.gif" alt="Leaper the frog walks east along the home pond into a pink portal and arrives in a meadow" width="560"></p>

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

## How to play

1. Pick an animal on the start screen.
2. Explore. Glowing pink portals sit where the water leaves each area: always east and west, and north or south when a side stream runs that way. Walk or swim into one to travel to the next area.
3. When your animal can't go any further (a catfish in a shallow creek, or a frog at the edge of a wide river), swap to another one with `1` to `4` or `C`.

<p align="center"><img src="docs/swap.gif" alt="Leaper can't leap a wide river, swaps to Tad the tadpole to swim across, then swaps back to Leaper on the far bank" width="560"></p>

Every area can be crossed from any portal to any other, though sometimes only by swapping. Areas are generated from their position, so going back through a portal always returns you to the same place. There's no score to beat and no way to lose.

## Controls

| Key | Action |
|---|---|
| `W` `A` `S` `D` or arrow keys | Move |
| `Space` | Hop, leap or breach |
| `1` to `4` | Swap to Leaper, Hopper, Tad or Big Fish |
| `C` | Swap to the next animal that fits here |
| `F` | Toggle mouse steering: your animal follows the cursor |
| Click | Hop toward the cursor (with mouse steering on) |
| Scroll, `+` / `-` | Zoom in and out |
| `M` | Toggle the whole-area map view |
| `0` | Reset zoom |
| `R` | Start or stop the rain |
| `N` | Sound on or off |
| `Esc` | Back to the start screen |
| `` ` `` (backtick) | Open or close the dev tools |

On the start screen, use the left and right arrows (or `A` / `D`) and press `Enter` or `Space`, or press `1` to `4` to pick directly.

On a phone or tablet the game shows a joystick and buttons (zoom, map, rain, sound, swap, back and hop). Tap an animal to select it, then tap again to start.

Mouse steering and sound settings are remembered between visits.

## Animals

| | Land | Lily pads | Shallows | Deep water | Rocks and trees | `Space` |
|---|---|---|---|---|---|---|
| **Leaper** (green frog) | yes | yes | | | leaps over | Long leap |
| **Hopper** (tree frog) | yes | yes | yes | | climbs over | Short hop |
| **Tad** (tadpole) | | | yes | yes | | Leaps out of the water |
| **Big Fish** (catfish) | | | | yes | | Breaches over sandbars and strips of land |

- Leaper is the fastest on land and has a long leap, but can't swim.
- Hopper is slow, but nothing on land blocks it, and it can wade.
- Tad is the fastest swimmer, but it is stuck in the water.
- Big Fish is the slowest and needs deep water, but breaches the furthest.

When you swap, the new animal appears at the nearest spot it can stand.

## Areas

![Six areas in daylight. Top row: forest, marsh, lake. Bottom row: rocky, river, meadow](docs/areas.png)

| Area | What it's like | Easiest for |
|---|---|---|
| **Pond** | One pond of any size, anywhere in the area, tilted and irregular, often with smaller pools nearby. The home pond keeps its original shape. | Anyone |
| **River** | A wide braided river with islands and shallow sandbars. | Tad, Big Fish |
| **Lake** | Open deep water with wooded islands and a thin shore. | Tad, Big Fish |
| **Marsh** | Scattered pools joined by reedy shallows. | Hopper, Tad |
| **Meadow** | Mostly land, with flowers, trees and a thin winding creek. | Leaper, Hopper |
| **Forest** | Dense trees around a creek and a pool or two. | Hopper, Leaper |
| **Rocky** | A grey field of boulders. | Hopper, Leaper |

Nearly half of all areas are mostly land. Many also have dead-end creeks that branch off the main water and narrow to nothing. Each area type has its own ground characters, colours, plants and minimap colour.

## Also in the world

- Sparks to collect in every area. Find them all and a new set appears.
- A day and night cycle, and rain that comes and goes on its own (or on demand with `R`).
- Ambient sound, generated in the browser.
- Fish, flies and other critters going about their business.
- A minimap that marks portals with a pink O, and smooth zoom from close-up to the whole area.
- The top right shows the area type and where you are relative to home. The footer counts the areas you've visited.

## Dev tools

Press `` ` `` (backtick) during play to open a small panel in the top right:

- **Walk anywhere** lets any animal cross water, rocks and trees.
- **Move speed** runs from 1x to 6x.
- **Time** jumps straight to day, dusk or night.
- **Next pond** travels west, north, south or east without finding a portal.
- **Shift+click** the map to teleport there (to the nearest spot your animal can stand, unless walk anywhere is on).

## Development

```bash
git clone https://github.com/Graham-Ince/pondway.git
```

Everything lives in `pondway.html`: markup, styles and script. Open the file in a browser, edit it, and refresh. No server is needed.

Where things are in the script:

| Name | What it does |
|---|---|
| `CHARS` | The four animals: speed, leap distance, colours and drawing code. |
| `canStand` | Where each animal is allowed to be. |
| `BIOMES`, `PAL` | Which area types exist, how often each comes up, and how each one looks. |
| `layout` | The water layout for each area type: rivers, pools, islands, sandbars and dead-end creeks. |
| `buildWorld` | Builds an area from its grid position: terrain, trees, rocks, plants, lily pads and portals. |
| `travel`, `swapTo` | Moving between areas and swapping animals. |
| `update`, `world` | The per-frame game logic and the ASCII renderer. |

`index.html` only redirects to `pondway.html`, so the GitHub Pages link above opens the game.
