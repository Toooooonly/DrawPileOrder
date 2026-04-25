# DrawPileOrder

Slay the Spire 2 mod that shows the local player's draw pile order during combat.

## Features

- Shows the draw pile in actual draw order, with the next draw at the top.
- Provides a draggable and resizable in-combat window.
- Shows the game's native card preview when hovering a card row.
- Hides safely outside combat or when the draw pile cannot be read.
- Reads local combat state only. It does not change cards, RNG, combat state, networking, or host logic.

## Install

Place this folder under the game's `mods` directory:

```text
mods/
  DrawPileOrder/
    DrawPileOrder.dll
    DrawPileOrder.json
    README.md
```

No `.pck` file is required for this version because the UI is created by code at runtime.
