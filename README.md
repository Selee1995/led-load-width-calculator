# LED Screen Load-Width Calculator

A single-page browser tool that answers one question before a used LED wall is bought or rigged: **how wide a screen can one Ethernet port on the sending card actually drive at this screen height?**

It takes pixel pitch, cabinet width and height, the target screen size, and the controller's loading figures, then returns:

- the cabinet grid (columns x rows) and the size actually built
- the pixel resolution and total pixel count
- the **load width per port** at that screen height, in cabinets and in metres
- how many ports the wall needs, and whether the card has enough
- the load on the busiest port band, and which limit is binding (pixel budget or maximum width per port)

No sign-up, no dependencies, no network calls. Open `index.html` and it runs.

## How the arithmetic works

```
cabinet px        = round(cabinet mm / pitch mm)
columns           = ceil(target width mm / cabinet width mm)
rows              = ceil(target height mm / cabinet height mm)
px per port (wide) = min( floor(port pixel capacity / screen height px), max width per port px )
whole columns      = floor(px per port / cabinet px width)
ports needed       = ceil(columns / whole columns)
card load          = total pixels / sending card pixel capacity
```

Every step rounds against the buyer: cabinets and ports round up, whole columns per port round down, so the result is a wall that can actually be built from whole cabinets.

The controller values shipped as defaults (2,300,000 px per card, 4 ports, 650,000 px per port, 512 px maximum width per port) are **placeholders for a gigabit-class sending card**, not a datasheet figure for any model. Replace them with the values from your own card and receiving card before planning an installation.

## Files

| File | What it is |
|---|---|
| `index.html` | The calculator (HTML, CSS and JavaScript in one file) |
| `used-led-wall-load-width-guide.html` | Buying guide: *Load Width Before You Buy: How Wide One Ethernet Port Can Actually Drive a Used LED Wall* |
| photographs | The two site photographs in the guide are served from usedled.net (`wp-content/uploads/2026/12/load-width-gs-unilumin.jpg` and `load-width-gs-fabulux.jpg`), so this repository stays text-only |

## Buying guide

The companion article walks through the same sums with five worked examples (P3.91 6 x 3 m, P3.91 6 x 6 m, P2.5 4 x 2 m, P4.81 wide cabinets, P6.67 outdoor), explains why a wall can sit at 73% of a card's pixel rating and still need a fifth port, and lists the five questions to ask a seller before paying a deposit.

Read it here: `used-led-wall-load-width-guide.html` (published with this repository on GitHub Pages).

## Who made this

Built by [Stellux](https://usedled.net/), the used LED display stock of [usedled.net](https://usedled.net/) — graded used LED walls, panels and spare parts for rental and fixed installation, each batch inspected, graded and burn-in tested before export.

More reading on usedled.net:

- [NovaLCT port mapping and loading: how to avoid a half-blank screen](https://usedled.net/novalct-port-mapping-and-loading-how-to-avoid-a-half-blank-screen/)
- [What a calibration file does on used LED panels for sale](https://usedled.net/used-led-panels-for-sale-calibration-file/)
- [Used LED display stock (catalogue)](https://usedled.net/products/)

## Corrections

If a formula or a worked example does not match your controller's documentation, open an issue with the card model and the figures — the guide is meant to be checked by hand.
