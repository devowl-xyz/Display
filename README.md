# Scraps

A screensaver-style office display: drifting sticky notes, notebook pages,
receipts, index cards and doodles pinned to a corkboard, with a clock.

Open `index.html` in a browser, or serve the folder with any static host.
It has no dependencies.

## Controls

| Input        | Action                          |
| ------------ | ------------------------------- |
| drag a scrap | move it (it keeps drifting after release) |
| `space`      | pause / resume                  |
| `n`          | add a new scrap                 |
| `f`          | toggle fullscreen               |

Scraps fade in, drift around the board, and fade out after 22–40 seconds.
The board keeps about 14 on screen. Reduced-motion users get slower drift.

## Editing content

The lines, to-do items, receipt items and doodle captions are arrays at the
top of the `<script>` block in `index.html`. Tuning constants (max scraps,
spawn and lifetime ranges, speed) sit just below them.
