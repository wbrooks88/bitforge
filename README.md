# Bitforge Mini Maker

Turn a short description, a hand-drawn pose, or your own pixel art into a flat, pixel-art standee mini for tabletop RPGs, ready for 3D printing.

**Use it:** https://wbrooks88.github.io/bitforge/

- 13 shaded pixel-art figures (9 heroes: fighter, rogue, wizard, cleric, ranger, barbarian, bard, berserker, knight; 4 monsters: skeleton, zombie, cultist, lich), each with its own drawn back view
- Recolor any figure (metal, cloth, skin and more), image upload (large images are scaled down automatically) and a pixel editor
- 2.8 mm standees (4.2 mm at 54 mm scale), the same thickness as the tab that clicks into the base: flat front and back with the colors and black lines level with each other, 4 layers deep, and the background fill set a little lower so the character stands out
- Click-in base with three fit tolerances and a fit test kit; one tab size per base size, so any base fits any figure of that size
- Optional real spool colors (Bambu PLA Matte or Basic) so the preview matches what prints
- Optional printer profiles for Bambu Lab printers with a 0.4 or 0.2 mm nozzle: the 3MF opens in Bambu Studio with the printer, filament and slicing settings already chosen
- Full spectrum color with Bambu PLA Palette (cyan, magenta, yellow, black, white): every color is a mix of those five spools, and the preview shows the predicted printed colors. Needs Bambu Studio 2.9.1 or newer. These figures print standing on their tab with supports, because the layers only mix on upright walls, so they take much longer than a normal multi-color print
- Shaded by default (10 to 15 filaments, 2 or 3 tones per material); the Flat style uses one color per material
- Printable detail: outlines are at least 2 pixels (0.5 mm) wide and color noise is cleaned up. Set the slicer's wall generator to Arachne so the thin black lines print whole
- Full color by default (no filament limit); Max colors folds to 8, 5 (tuned), 4, 3 or 2 filaments
- Random hero goes through every figure in a random order before any repeats, with a new name on every click
- Exports STL, 3MF (one part per filament for PrusaSlicer, OrcaSlicer and Bambu Studio) and OBJ, at 28, 32 or 54 mm scale

Everything runs in the browser from the single `index.html` file; there is no backend.
