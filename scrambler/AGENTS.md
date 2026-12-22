# Scrambler: editing rules

The game lives in one file: `public/scrambler.html`.
It is served at `/scrambler.html`.
This folder holds its docs only. Nothing here is published.

## Rules

- Keep it one self-contained HTML file. No build step, no framework.
- Do not link the page from the site. Keep the `noindex` meta tag.
- Load external scripts only from cdnjs, with pinned versions (pdf-lib 1.17.1, JSZip 3.10.1).
- Never upload images or call external APIs. All processing stays in the browser.
- Keep the engine inside `engineFactory()`. It must run both in the Worker and on the main thread.
- Keep recipes (data) apart from transformations (code).
- Every level starts from the original image. Never apply transformations cumulatively.
- Keep output deterministic: same images, settings and seed give the same bytes.
- Use the seeded RNG (`rng(...)`), never `Math.random`, in the engine.
- Escape user text (filenames, answers) before putting it in HTML.
- Pass PDF text through `pdfSafe()`. Standard fonts only cover WinAnsi.
- Read `DESIGN.md` before changing behaviour. Update it when a global decision changes.

## Versioning

- The version is `VERSION` in the script and the `vX.Y.Z` in the header. Keep both in sync.
- Use semver. Bump on every change that ships.
- Patch: fixes.
- Minor: new features.
- Major: same settings and seed give different output.
- One commit per version. Put the version in the commit message.

## Testing

- Serve `public/` locally (`python3 -m http.server`) and open `/scrambler.html`.
- Inject test files from JS with `handleFiles([...])`. Drag and drop cannot be scripted.
- Check: import (JPG, PNG, ZIP, a bad file), generation, preview strip, PDF page count, determinism.
