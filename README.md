# Bitforge Mini Maker

Turn a short description, a hand-drawn pose, or your own pixel art into a flat, pixel-art standee mini for tabletop RPGs, ready for 3D printing.

**Use it:** https://wbrooks88.github.io/bitforge/

- 15 shaded pixel-art figures (11 heroes: fighter, rogue, wizard, cleric, ranger, barbarian, bard, berserker, knight, blue dragonborn, dragonborn jester; 4 monsters: skeleton, zombie, cultist, lich), each with its own drawn back view
- Recolor any figure (metal, cloth, skin and more), image upload (large images are scaled down automatically) and a pixel editor
- 2.8 mm standees (4.2 mm at 54 mm scale), the same thickness as the tab that clicks into the base: completely flat front and back, with the colors, black lines and background gaps all level with each other and the colors 4 layers deep
- Click-in base with three fit tolerances and a fit test kit; one tab size per base size, so any base fits any figure of that size. The base follows the scale: 25 x 4 mm at 28 mm, 32 x 5 mm at 32 mm, 50 x 6 mm at 54 mm, and can be changed after
- Full spectrum printing (the default) mixes every color from five Bambu PLA Palette spools (cyan, magenta, yellow, black, white), and the preview shows the predicted printed colors. It needs Bambu Studio 2.9.1 or newer, and "Mixed color sublayer" is already on in the 3MF. Three ways to lay it out:
  - **Standing up**: the best colors, because the layers mix best on upright walls. The figure stands on its tab with supports, so it takes much longer
  - **Lying flat**: about an hour, no supports. The front mixes from thin see-through films stacked on top of each other. The back starts on the plate, where the first layer can't mix, so it loses much of its color
  - **Two flat halves to glue**: front and back print side by side with their colors up, so both sides keep them. Glue them back to back and click them into the base together
- Ordinary spools, lying flat, one color each: 4 or 5 filaments (chosen by hand for each figure), 8, or every color
- Printer profiles for Bambu Lab printers with a 0.4 or 0.2 mm nozzle (H2C by default): the 3MF opens in Bambu Studio with the printer, filament and slicing settings already chosen. "Any slicer" writes a plain 3MF for prints with ordinary spools
- Real spool colors for ordinary spools (Bambu PLA Matte or Basic), so the preview matches what prints
- Shaded by default (10 to 15 filaments, 2 or 3 tones per material); the Flat style uses one color per material
- Printable detail: outlines are at least 2 pixels (0.5 mm) wide and color noise is cleaned up. Set the slicer's wall generator to Arachne so the thin black lines print whole
- Random hero goes through every figure in a random order before any repeats, with a new name on every click
- Exports 3MF, STL and OBJ (the last two always lie flat, since they can't carry color mixes), at 28, 32 or 54 mm scale

Everything runs in the browser from the single `index.html` file; there is no backend.
