# Drawings

The 702 with the View plate: the main parts of the listing site and how the page travels from the owner's photographs to a visitor's browser, drawn in the manner of an antique patent drawing. The standard is in `constitution/DOCUMENTATION.md`, "Drawings". For the precise picture, see `docs/ARCHITECTURE.md`.

![Plate: photographs passing through the photo tools into the page, and the page passing the test gate and the deploy to a visitor's browser](plate.svg)

A decorative plate. It is not a patent or a patent application.

## Key

One row per reference numeral on the plate. Numerals go up in twos so a part can be added later without renumbering.

| No. | Part |
| --- | --- |
| 10 | The original photographs, kept as they arrived (`photos-original/`) |
| 12 | The photo tools: import a photo into a slot and tone it down, then make a WebP copy (`tools/import_photo.py`, `tools/optimize_photos.py`) |
| 14 | The photo slots: one named file per place on the page (`site/assets/photos/`) |
| 16 | The listing page and its stylesheet (`site/index.html`, `site/styles.css`) |
| 18 | The script: theme toggle, photo auto-loader, reveal, scrollspy, lightbox (`site/app.js`) |
| 20 | The test gate: the structural suite must pass before anything is published (`tests/test_site.sh`) |
| 22 | The deploy: every push to `main` publishes `site/` (`.github/workflows/deploy-pages.yml`) |
| 24 | The host, GitHub Pages, an outside service |
| 26 | The visitor's browser |
| 28 | The letter: an email link to ask for a viewing, the page's only outbound action |

Left off the plate: the offline demo page (`demo.html`), the timelapse video, the not-found page, the browser test suites that run only locally, and the domain's DNS (`docs/DOMAIN_SETUP.md`).

## How it is made

`plate.svg` is drawn by hand as SVG: there is no generator in this repository. It loads no external fonts, images, or scripts. When a part the plate shows is added, removed, or renamed, edit the figure and the key in the same change.

```bash
bash constitution/scripts/check_drawings.sh .
```
