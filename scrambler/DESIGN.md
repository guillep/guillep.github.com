# Scrambler: design decisions

## Purpose

- Make an image-guessing game.
- Each image gets a series of versions. Each one is easier than the last.
- The main output is a PDF slide deck. It must play offline in any PDF viewer.
- The ZIP export (images and a manifest) is optional.

## Architecture

- One static HTML file, plain JavaScript.
- Not React/Vite as the original spec suggested. One file fits `public/` with no tooling.
- pdf-lib and JSZip come from cdnjs. The page needs internet on first load. The PDF does not.
- No service worker.
- Image processing runs in a Web Worker with OffscreenCanvas. If that is missing, it runs on the main thread.
- Images are processed one at a time. Generation can be cancelled.

## Naming

- App name: Scrambler. Used in the header, tab title, PDF Creator and ZIP manifest.
- UI and PDF text are in English. Multilingual comes later.
- Sections: Images (n), Effects (Levels per image, Levels table, Preview), Generated levels, Slide preview. Sidebar: Export, Export options, Advanced.
- Levels are named by number only. Difficulty labels (Very hard, Easy…) were removed in v9.0.0: they only fit a fixed number of levels.
- "Solution" for the reveal slide, "Solutions" for the final PDF section. Not "Answer key".

## Layout

- One page, no wizard steps. Changed in v6.0.0.
- Main column, one scroll: Images (gallery and drop zone), Effects with Preview, Generated levels, Slide preview.
- Right sidebar, sticky: Export button with a format dropdown (PDF / ZIP), progress, Cancel, Export options, Advanced, Reset.
- No Generate button (since v8.0.0). Generation runs in the background 600 ms after images or settings change.
- Export first waits for, or finishes, any pending generation, then builds the file.
- Export options (collapsed by default): title, subtitle, aspect ratio, background, what the slides show.
- Advanced: seed, processing size, PDF image format and JPEG quality, file size warning.
- A failed image is retried only after settings change. Export leaves it out with a warning.
- Below 900 px wide the sidebar goes under the main column.
- Mobile (below 640 px, since v10.1.0):
  - The Export box is a fixed bar at the bottom of the screen.
  - Each Effects row becomes a card: order and on/off on the left, hardest and easiest side by side, options below.
  - Inputs use 16 px text so iOS does not zoom.
  - No horizontal page scroll. Image strips scroll on their own.
- Touch screens: drag and drop does not work, so image cards show ‹ › buttons to reorder.
- Files can be dropped anywhere on the page.
- Every change re-renders the preview, generated levels and slide preview. Levels from old settings are marked for regeneration.

## Levels

- Number of levels: 2–12, default 4.
- The solution (the original) is not a level. It comes after them: 4 levels give 4 + 1 slides per question.
- Every image uses the same recipe per level. No per-image difficulty.
- You set the hardest and easiest recipe. Levels in between are interpolated.
- Interpolation is linear for every technique, from hardest to easiest.
- A slow curve (t^1.6) was tried in v3. The drop in difficulty did not feel noticeable. Tune difficulty with the hardest values instead.
- Default columns with 4 levels: 24, 19, 15, 10.
- Any cell in the levels table can be edited by hand. The table is collapsed by default.
- Changing the level count or the endpoints rebuilds the table and drops hand edits.
- The page warns when a transformation does not get easier at every level.

## Transformations

- One Effects table: per technique, an on/off box, hardest value, easiest value and options.
- The collapsed Levels table shows and edits the per-level values.
- Defaults when turned on: pixelation 10→20 blocks, blur 100→20.

- The order is configurable (since v6.1.0): arrows on each row of the Effects table. Rows apply top to bottom.
- Default order (since v7.0.0): pixelate, blur, scramble.
- Scramble last keeps piece edges sharp: blur and pixelation act on the original, then pieces are shuffled.
- The order is saved in settings and is part of the generation key.

- **Scramble** (on by default). It always shuffles 100% of the pieces. Every piece moves.
  - Pieces are squares. Each level sets the number of pieces along the short side (since v10.0.0).
  - Piece size = short side / pieces. The long side gets as many pieces as fit, rounded.
  - Before v10 the count was always columns. Landscape images got pieces that were too big.
  - Default: 24 columns down to 10. The easiest level must still be a challenge. 1 means off.
  - Pieces are copied without smoothing.
  - Each level uses its own seed.
- **Pixelate** (off by default). The value is blocks along the long side. 0 means off. Nearest or bilinear upscaling.
- **Blur** (off by default). Gaussian, made from three box blurs. It is our own code, not canvas `filter`, so it gives the same result in every browser. The radius is in px for a 1000 px image and scales with image size. Uses premultiplied alpha.
- **Noise** was removed in v5.0.0. It hid little: shapes and colours stayed readable. Do not add it back without a reason.

## Determinism

- Image id: hash of the file's bytes and its size. It does not depend on the filename or the order.
- Image seed: global seed plus image id.
- Same files, settings and seed give the same PNGs.

## Settings

- Seed, processing size and file size warning live in a collapsed Advanced panel.

- All settings are saved in `localStorage` (`scrambler.settings.v5`), including hand-edited recipes.
- Saved settings are merged onto the defaults. Unknown or wrong-typed keys are ignored.
- "Reset to defaults" clears them back.
- Change the key when the settings shape breaks.

## Preview

- The preview uses the first image at up to 1000 px.
- It used to be 480 px, which looked blurry when enlarged.

## Images

- Decoded with EXIF orientation applied.
- Downscaled for processing to a max long side (default 1600 px).
- Generated levels are PNG.

## PDF

- 16:9 by default (960×540 pt), 4:3 (720×540 pt), or 9:16 portrait for phones (540×960 pt, since v10.3.0).
- Solution pages use a 3×2 grid, or 2×3 in portrait.
- Slides: a title slide, then every level of every question in order, then a "Solutions" divider, then solution pages with 6 per page.
- Game slides show the question number. The level number ("Level 2 / 4") is optional. The last slide of each question says "Solution". No filenames or answers.
- The answer for each question can be edited. It defaults to the filename without its extension.
- Level images are JPEG, or PNG if the image is transparent. You can choose always PNG.
- The original is embedded as is when safe: PNG files, and JPEGs with no rotation. Otherwise it is re-encoded.
- Each image is embedded once and reused on the solution pages.
- Helvetica only (standard font). Characters outside WinAnsi become `?`.

## Privacy

- Nothing leaves the browser.
