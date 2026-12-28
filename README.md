# PAriPaint

A prototype painting app for phones, tablets and desktops. One HTML file, no build step, no dependencies.

## Run it

Open `index.html` in a browser, or serve the folder to reach it from a phone or tablet on the same network:

    python3 -m http.server 8000

## What it does

- **Brushes:** ink pen, pencil (paper grain), marker, calligraphy, airbrush, eraser, smudge
- **Fill and eyedropper:** adjustable tolerance, can read line art from other layers
- **Stylus:** pressure sensitivity, the pen's eraser end, fingers switch to moving the canvas once a pen is seen
- **Layers:** up to 12, with opacity, blend modes, transparency lock, duplicate, reorder, merge and paper color
- **Canvas:** pinch to zoom and rotate, flip view, mirror drawing, stroke smoothing
- **Saving:** autosaves in the browser, exports PNG

## Controls

| Action | Touch | Keyboard or mouse |
| --- | --- | --- |
| Undo / redo | two / three finger tap | Ctrl+Z / Ctrl+Shift+Z |
| Move, zoom, rotate | two fingers | Space+drag, scroll wheel |
| Brush size | size slider | `[` and `]` |
| Pick a color | eyedropper | Alt+click |
| Tools | toolbar | B P M C A E S G I H |
| Fit / flip view | toolbar | 0 / F |

## Not there yet

Selection and transform, text, shapes, clipping masks, custom brushes, PSD import/export and multiple saved paintings.
Autosave keeps one painting in the current browser only.
