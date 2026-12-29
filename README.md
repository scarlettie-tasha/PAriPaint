# PAriPaint

A prototype painting app for phones, tablets and desktops. One HTML file, no build step, no dependencies.

## Run it

Open `index.html` in a browser, or serve the folder to reach it from a phone or tablet on the same network:

    python3 -m http.server 8000

## What it does

- **Symmetry and mandalas:** mirror left and right, top and bottom or four ways, or draw mandalas of 6, 8 or 12
- **Hold to snap:** draw a line, circle, oval or rectangle and hold still to tidy it
- **Time-lapse:** replay your painting and save it as a video
- **Color helpers:** opposite, neighbour, triad and shade suggestions, plus your own saved colors
- **Make it yours:** accent color, and a cat you can name and recolor who suggests things to draw
- **Text and effects:** text on its own layer; blur, color adjustments, pixelate, grain and more
- **Reference window:** a floating picture you can move, resize, fade, flip, sample colors from or add to the canvas
- **Toolbar:** folds into one button; a preview shows the brush size while you change it
- **Logo themes:** Pixelated (with random art facts), Arcade, Comic and Chalkboard
- **Settings:** color themes or your own background picture, left-handed layout, pressure feel, touch gestures, brush outline, Mochi, undo history, keyboard shortcuts
- **References:** a Pinterest button on the start menu opens it in a new tab
- **Mochi the cat:** press Exit and she offers a few kind words; taking a break returns you to the start menu
- **Start menu:** continue your artwork, or pick a preset or custom canvas size
- **Pixel Studio:** 8 to 512 px canvases with a hard-edged pencil, pixel-perfect lines, line, rectangle and ellipse tools, grid, exact fill, and sharp PNG export at up to 16×
- **Brush library:** ink pen, pencil, marker, calligraphy, airbrush, chalk, splatter, hard round
- **Your own brushes:** create and edit them with a test pad, including tips made from a picture; export and import as `.paribrush.json`
- **Eraser and smudge:** the eraser can use any brush from the library
- **Fill and eyedropper:** adjustable tolerance, can read line art from other layers
- **Stylus:** pressure sensitivity, the pen's eraser end, fingers switch to moving the canvas once a pen is seen
- **Layers:** up to 12, with opacity, blend modes, transparency lock, duplicate, reorder, merge and paper color
- **Canvas:** pinch to zoom and rotate, flip view, stroke smoothing
- **Saving:** autosaves in the browser, exports PNG

## Controls

| Action | Touch | Keyboard or mouse |
| --- | --- | --- |
| Undo / redo | two / three finger tap | Ctrl+Z / Ctrl+Shift+Z |
| Move, zoom, rotate | two fingers | Space+drag, scroll wheel |
| Brush size | size slider | `[` and `]` |
| Pick a color | eyedropper | Alt+click |
| Tools | toolbar | B E S G I H |
| Brush library | tap Brush again | press B again |
| Fit / flip view | toolbar | 0 / F |

## Not there yet

Selection and transform, text, shapes, clipping masks, importing brushes from other apps, PSD import/export and multiple saved paintings.
Autosave keeps one painting and your brushes in the current browser only. Export brushes to back them up.
