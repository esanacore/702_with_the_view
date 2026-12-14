# 702 with the View

<!-- CONSTITUTION_START -->
[![Eric's Engineering Constitution](https://img.shields.io/badge/Eric's%20Engineering%20Constitution-Adopted-blue)](https://github.com/esanacore/engineering-constitution)
<!-- CONSTITUTION_END -->

Current version: **1.8.0** · Live at **[702withtheview.com](https://702withtheview.com)**

**Offline demo:** [`demo.html`](demo.html) is a self-contained copy of the
listing page (styles and script inline, photos from `site/assets/`) for
reviewing the site from a clone without a network connection. The live site
is canonical.

**Drawing:** [`docs/drawings/plate.svg`](docs/drawings/plate.svg) shows the
site's parts on one page, in the manner of an antique patent drawing; the
numbered key is in [`docs/drawings/README.md`](docs/drawings/README.md).

The listing website for **702 with the View** — an apartment for rent with an
all-new GE Appliances kitchen (including a French-door refrigerator whose
icemaker runs off a filtered cold-water line) and a completely remodeled
bathroom (smart medicine cabinet with defogger, lighting, shelving, and
outlet/USB power; a fan with built-in lighting and a Bluetooth speaker).

The site is dependency-free static HTML/CSS/JS, published straight from this
repository: **every push to `main` deploys automatically to GitHub Pages**
at `702withtheview.com` (domain names cannot contain underscores, so the
repo name and domain differ deliberately — see `docs/DOMAIN_SETUP.md`).

## Getting Started

No build step, no packages. Clone and open:

```bash
git clone --recurse-submodules https://github.com/esanacore/702_with_the_view.git
```

## Run

Open `site/index.html` in a browser, or serve the directory:

```bash
python -m http.server 8000 --directory site
```

## Test

```bash
bash tests/test_site.sh
```

That runs all four suites in order:

| Suite | What it checks | In CI? |
| --- | --- | --- |
| `test_site.sh` (`T-xxx`) | Structure: sections, feature copy, photo slots, no external dependencies | Yes — gates every deploy |
| `test_layout.sh` (`L-xxx`) | Real geometry in a browser: photos contained, captions visible, no horizontal scroll (desktop + mobile × light + dark) | Skips (no browser on runners) |
| `test_interactions.sh` (`I-xxx`) | Behavior: theme toggle, photo loading, reveal, scrollspy, lightbox | Skips |
| `test_coverage.sh` | **Measured** coverage of `site/app.js` — fails below 100% line and block | Skips |

The browser suites need the local gstack browse/Playwright install; they
skip cleanly when it's missing, so the structural suite is what CI enforces.

## Project Structure

```text
702_with_the_view/
├── site/                     ← The website (what GitHub Pages publishes)
│   ├── index.html            ← Single-page listing
│   ├── 404.html              ← Themed not-found page
│   ├── styles.css            ← All styling (no frameworks)
│   ├── app.js                ← Theme toggle, photo auto-loader, reveal, scrollspy, lightbox
│   ├── robots.txt            ← Crawl policy, points at the sitemap
│   ├── sitemap.xml           ← Canonical URL for search engines
│   └── assets/
│       ├── photos/           ← Drop <slot>.jpg here — slots auto-fill (see its README)
│       └── videos/           ← Sunrise timelapse (H.264) + its poster frame
├── tests/
│   ├── test_site.sh          ← Structural suite (T-xxx) + runner for the rest
│   ├── validate_html.py      ← HTML/a11y validator (V-xxx) — stdlib, runs in CI
│   ├── check_gallery.py      ← Gallery integrity (G-xxx): slots, files, rows — stdlib, runs in CI
│   ├── test_layout.sh        ← Geometry + WCAG contrast in a browser (L-xxx)
│   ├── layout_assertions.js  ← In-page measurements behind that suite
│   ├── test_interactions.sh  ← Behavior of every app.js path (I-xxx)
│   ├── test_coverage.sh      ← Gate: fails below 100% coverage of app.js
│   └── coverage.js           ← V8 profiler harness behind that gate
├── tools/
│   ├── import_photo.py       ← Imports a photo into a slot; tones down HDR/MLS sources, keeps the original
│   └── optimize_photos.py    ← Generates the .webp derivatives the page prefers
├── photos-original/          ← Untouched source of every edited photo (never deployed)
├── docs/                     ← Governance + project docs
│   ├── PROPERTY_MANUAL.md    ← Resident guide: appliances, models, how-tos
│   ├── DOMAIN_SETUP.md       ← Domain purchase, DNS, and TLS record
│   ├── TEST_PLAN.md          ← Suites, coverage targets, gap log, branch matrix
│   ├── ARCHITECTURE.md       ← Layers and structure
│   └── adr/                  ← Architecture decision records
├── wiki/                     ← Published to the GitHub wiki on push
├── .github/workflows/        ← Pages deploy + constitution CI gates
├── constitution/             ← Eric's Engineering Constitution (git submodule)
├── TODO.md                   ← Living roadmap
└── CHANGELOG.md              ← User-facing changes
```

## Updating the Site (owner cheat-sheet)

Every update is: edit → `git add -A && git commit -m "..." && git push`.
The push deploys automatically (tests run first; a bad change never
replaces the live site).

| To change…      | Do this |
| --------------- | ------- |
| **Photos**      | Drop/overwrite `site/assets/photos/<slot>.jpg` (names in that folder's README), then run `python tools/optimize_photos.py`. No HTML edits — slots auto-fill. For an over-bright or neon-coloured source, use `python tools/import_photo.py SRC SLOT` instead of copying: it corrects the photo and keeps the original in `photos-original/`. |
| **Rent / availability / facts** | Edit the `<dl class="facts">` block in `site/index.html` (search for `TBD`). |
| **Any copy**    | Edit `site/index.html` — it's plain HTML, headings and paragraphs. |
| **Appliance models & manuals** | `docs/PROPERTY_MANUAL.md` (not page copy). |

Preview locally before pushing: `python -m http.server 8000 --directory site`
→ http://localhost:8000.

## How Publishing Works

```mermaid
flowchart LR
    A[Edit site/ locally] --> B[git push to main]
    B --> C{CI}
    C -->|tests/test_site.sh| D[Constitution gates]
    C -->|deploy-pages.yml| E[GitHub Pages build]
    E --> F[https://702withtheview.com]
```

Push to `main` → the deploy workflow runs the test suite, uploads `site/` as
the Pages artifact, and publishes. Nothing else to remember.

## Documentation

- Property manual (appliances, model numbers, how-tos): `docs/PROPERTY_MANUAL.md`
- Domain purchase & DNS: `docs/DOMAIN_SETUP.md`
- Roadmap: `TODO.md`
- Changelog: `CHANGELOG.md`
- Architecture decisions: `docs/adr/`
- Operations runbook: `docs/OPERATIONS.md`
- Product requirements: `docs/PRODUCT_REQUIREMENTS.md`

## Contributing

Before completing work:

- Update tests.
- Update documentation.
- Update TODO.md.
- Update CHANGELOG.md for user-facing changes.
- Review security impact.
