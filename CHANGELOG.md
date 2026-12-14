# Changelog

All notable user-facing changes to this project should be documented in this file.

This project follows semantic versioning.

## Unreleased

### Added

- **Plate added** (`docs/drawings/plate.svg`): the site's parts on one page,
  in the manner of an antique patent drawing, with a numbered key in
  `docs/drawings/README.md` and a link from `README.md`. The "keep the
  drawings current" rule joins the agent instruction files (Engineering
  Constitution 1.57.0, ADR-0008).
- **Property Manual: kitchen appliance models recorded** from the owner's
  sales order (delivered 2026-07-28): LG LFCS22520S refrigerator, GE
  GRF500PVSS electric range, GE GDT650SYVFS dishwasher and GE JVM3160RFSS
  over-the-range microwave, each linked to the manufacturer's support page
  that hosts its manual, with the purchase record and supplied accessories.
  Serial numbers, the bathroom fixtures and the water filter remain TBD. The order shows the refrigerator is LG, not
  GE as the page copy says; that wording is flagged for the owner in
  `TODO.md`, not changed.
- **Offline demo page** (`demo.html` at the repository root): a
  self-contained copy of the listing page with its styles and script inline,
  labeled as an offline copy, for review without a network connection. Photos
  and the video load from `site/assets/` by relative path; the contact section
  points to the live site rather than repeating the agent's details. Linked
  from the README. Agent instruction files now carry the "keep the demo page
  current" rule.

### Changed

### Fixed

## 1.8.0 — 2026-09-18

### Added

- **All 22 remaining photos from the listing agent's post** (the 23rd is the
  boat parade, already on the page at higher resolution). The kitchen,
  bathroom, medicine-cabinet and bedroom placeholders are now real photos,
  and 18 new slots were added: eleven in the main gallery (more living-room,
  dining, bathroom, bedroom and deck angles, and a marsh sunset) and seven in
  the community gallery (pool, gym, dock, gatehouse, aerial and two sunsets). The page
  now shows 30 photos and both galleries fill complete rows. The agent's
  virtually staged bedroom image is captioned as such.
- The medicine-cabinet tile is now captioned "Medicine cabinet & Bluetooth
  vent fan": the photo shows both.
- **Rent, availability and lease terms** in Details, replacing the TBD
  placeholders: $3,150/month, available now, one-year lease, board approval,
  700+ credit score. Source: the agent's listing, confirmed 2026-08-25.
- **`tools/import_photo.py`** imports a photo into a slot and tones down
  over-processed sources: a local highlight pull plus saturation trimmed on
  the loudest pixels only. It measures first, so a well-exposed photo passes
  through untouched. It applies EXIF orientation, only trims letterbox bars
  that are flat and under 15% of a side, validates the source before
  touching anything, and rejects unsafe slot names. Guarded by T-046 (14
  self-test cases; reports SKIP, not PASS, where Pillow/numpy are absent).
- **Gallery integrity checker** (`tests/check_gallery.py`, G-001..G-008), run
  by the full suite and in CI. Each rule is a regression test for a mistake
  made during this import: a duplicated tile, two dropped tiles whose photos
  were left stranded, a lone tile on its own row, and a virtually staged
  image whose disclosure lives only in its caption. It also rejects photo
  files app.js can never load (`pool.JPG`, `pool.jpeg`) and originals that
  belong to no slot. Its 13-case self-test proves every rule can fail, and
  that no case passes on the strength of a different rule. Declared as FR-017.
- **I-025**: a tile whose photo is missing keeps its placeholder. The real
  page no longer has an empty tile, which had quietly made that assertion
  in I-020 vacuous.
- A `caption-only` coverage fixture, so `app.js` coverage no longer depends
  on the real page happening to contain a tile without alt text.
- **`photos-original/`: the real, unedited source of every edited photo**,
  kept byte for byte (27 files). It sits outside `site/`, so it is never
  deployed. The import tool writes it automatically, which also makes any
  correction redoable from the true original. Guarded by T-046 and G-008.
- **Holiday boat parade photo** in the community gallery (new `boat-parade`
  slot). The owner's portrait shot was cropped to the gallery's 4:3 so the
  lit skyline and the lead boat both stay in frame instead of relying on a
  centred `object-fit` crop; WebP derivative generated (96 KB).
### Fixed

- **The footer no longer says the listing is "not yet available".** It
  contradicted the hero ("Now available") and Details. The owner confirmed
  the unit is available now. T-039 keeps the three in agreement.

### Changed

- **Interior size is now 800 sq ft** (was 655, from Zillow), by the owner's
  decision and matching the agent's listing. Updated in Details and in the
  JSON-LD; T-036 now requires the two to agree.
- **Refrigerator placeholder tile removed**: there is no dedicated photo
  for it, and the fridge is visible in the kitchen photo. No "Photo coming
  soon" frames remain on the page.
- **WebP quality 80 → 72** (`tools/optimize_photos.py`) and all derivatives
  regenerated, so 30 photos still fit the 3 MB budget (2.75 MB measured).
- **T-102 now counts the WebP where one exists**, because that is what the
  page downloads; it previously summed the JPEG fallbacks, which the browser
  never fetches when a WebP is present.
- **Four existing photos re-toned** with the import tool: the tennis courts,
  community aerial, main water view and boardwalk had the neon HDR look of
  their MLS sources. Same framing, calmer colour.
- **Contrast checking now covers every text run on the page, not a list.**
  `tests/layout_assertions.js` measured contrast by iterating a hand-written
  list of ~15 selectors. That list reached 55 of 123 text-bearing elements:
  every `h2`/`h3`, all twelve figcaptions, the `dt` terms and every button
  went unchecked — and the pass looked healthy because the elements it did
  cover passed. It now walks the DOM's text nodes, so it has no such blind
  spot. Measured coverage went from 55 elements to **127 text runs**.

  The palette passes at the wider coverage; nothing was wrong here. The
  rewrite was prompted by the sibling PicklesToys repo, where the same
  selector-list pattern hid a badge at 1.25:1 through three releases.
- Contrast now uses the correct WCAG floor per element — 3:1 for large text
  (>=24px, or >=18.66px bold), 4.5:1 otherwise — rather than a flat 4.5:1,
  which would have reported display headings as failures once covered.
- `effectiveBackground()` composites the whole ancestor stack rather than the
  first coloured layer onto the page background, which matters where a
  translucent panel sits on a tinted band.
- `L-xxx-5` now reports and asserts the number of text runs measured, so a
  collapse in coverage fails the suite instead of passing quietly.

## 1.7.0 — 2026-08-19

### Added

- WebP delivery: photos now load as WebP (**282 KB lighter, ~23%**) with
  automatic fallback to the JPEG if no WebP exists, so the owner's
  drop-a-JPG workflow is unchanged. `tools/optimize_photos.py` generates
  the derivatives; T-045 flags any photo missing one.
- ADR-0003 recording the two-tier test strategy (CI-enforceable vs
  browser-local) and why structural proxies back the browser checks.

### Changed

- Repository cleanup: the four merged `chore/*` branches are deleted, so
  `main` is the only branch. Test IDs now read in ascending order, the
  README structure tree matches the tree on disk, and the session plan and
  handoff notes reflect the current state.

### Fixed

## 1.6.0 — 2026-08-19

### Added

- HTML + accessibility validator (`tests/validate_html.py`, stdlib only, so
  unlike the browser suites it **runs in CI**): checks tag nesting, duplicate
  ids, missing alt text, heading order, landmarks, button names, and dangling
  aria references. It self-tests against ten deliberately broken fixtures
  first, because a validator that cannot fail proves nothing.
- Page-weight budget: core files under 200 KB,each photo under 400 KB, and the
  initial payload under 3 MB (T-100..T-102).

### Changed

- Cabinet diagram corrected to the real fixture: lighting now runs the full
  perimeter of the mirror with rounded corners, and the outlet/USB block sits
  in the top right corner (owner correction).

### Fixed

- The page had no `<main>` landmark, so screen-reader users had no way to
  skip to content; the skip link pointed at the gallery instead. Added a
  proper landmark, retargeted the link, and the scrollspy now sets
  `aria-current` so the section being read is announced, not just underlined.

### Added

- Medicine-cabinet diagram: hovering or focusing a feature (defogger,
  lighting, shelving, outlet/USB) highlights that part of a CSS-drawn
  cabinet. Like the water-path diagram, it uses no JavaScript.
- A real poster frame pulled from the timelapse itself, replacing the
  stand-in dusk photo.

### Changed

- **Timelapse re-encoded: 38 MB → 6 MB (-85%).** The camera file was HEVC,
  which Chrome and Firefox frequently refuse to play, so the video may not
  have played at all for many visitors; it is now H.264 at 1440px wide
  (the player is 720px), quality visually unchanged.

## 1.4.0 — 2026-08-18

### Added

- "Where your ice comes from": an interactive diagram tracing the water
  path — building supply → dedicated inline filter → GE refrigerator →
  icemaker. Nodes respond to hover and keyboard focus, connectors show
  flow direction, and it's built entirely in CSS, so there is no script to
  fail (the property-feature visualization first sketched at kickoff).
- `robots.txt` and `sitemap.xml` so search engines can crawl the listing.
- `theme-color` meta tags: mobile browser chrome now matches the page in
  both light and dark.
- Automated contrast testing: the layout suite measures every text
  element against its painted background in both themes at both widths
  and fails below the WCAG AA 4.5:1 floor (L-xxx-5).

### Changed

- The design system now separates accent colors by role: `--accent` is for
  button backgrounds, and a new `--link` token carries text and lines. A
  single accent used for both is what allowed the contrast bugs below.

### Fixed

- **Unreadable text in both themes.** Links measured 2.0:1 on white and
  section labels 2.2:1; the new diagram's label measured 1.04:1 on
  near-black (effectively invisible). All text now measures 5.5:1 or
  better in light and 8:1 or better in dark.
- Layout suite aborted after its first block when a check passed, because
  the passing branch left a non-zero status as the function's last
  command under `set -e` — three of four matrices were silently skipped.
- Contrast helper misread Chrome's `color(srgb …)` values (0–1 floats) as
  0–255 channels, reporting a passing element as a failure; it now parses
  both notations and composites translucent layers.

## 1.3.0 — 2026-08-17

### Added

- Interaction test suite (`tests/test_interactions.sh`, 19 checks): drives
  the real page in headless Chromium and asserts every behavior — theme
  toggle and persistence, OS-theme following, storage-failure resilience,
  photo auto-loading and alt fallbacks, scroll-reveal, scrollspy, and all
  lightbox paths. Branches unreachable by normal browsing are covered with
  fixture variants (stubbed APIs, stripped markup, empty photo directory).
- Measured coverage gate (`tests/test_coverage.sh` + `tests/coverage.js`):
  runs the page under V8's profiler and **fails below 100% line and block
  coverage** of `site/app.js`. Current: 176/176 lines, 0 uncovered blocks.
- `docs/TEST_PLAN.md` coverage matrix mapping every branch to its check.

### Changed

- The full suite (`bash tests/test_site.sh`) now chains all four suites:
  structural → layout → interaction → coverage. Each browser-dependent
  suite SKIPs cleanly where its tooling is absent, so CI is unaffected.
- Simplified `site/app.js`: the photo loader iterates frames directly
  (removing a redundant guard) and the scrollspy's unreachable null check
  is gone. Both were dead branches that no user path could reach — deleted
  rather than papered over with contrived tests.

## 1.2.0 — 2026-08-03

### Added

- Rich link previews: Open Graph + Twitter-card tags with the aerial view,
  canonical URL, and schema.org `Apartment` structured data (address,
  size, amenities) for search engines.
- Gallery lightbox: click any photo for a full-screen view; arrow keys
  navigate, Escape closes, keyboard-focusable photos (Enter/Space opens).
- Sunrise timelapse video section (owner-shot) with click-to-play.
- Themed 404 page.
- Accessibility: skip-to-content link and a consistent visible focus ring.

### Changed

- The timelapse defers its ~38MB download until played
  (`preload="metadata"`) and shows the dusk view as its poster frame.
- Kitchen copy simplified with accurate details; filtered-water tile text
  shortened; waterfront-lawn photo relabeled "Beautiful marshlands" (owner
  edits).

## 1.1.0 — 2026-08-03

### Added

- Owner photos: living room (vaulted ceiling, water view) and the dusk
  view; waterfront-lawn photo upgraded. 7 of 12 slots now filled.
- Layout regression suite (`tests/test_layout.sh`): renders the real page
  in headless Chromium and asserts photos stay inside their figures,
  captions are never buried, and the page never scrolls horizontally —
  at desktop and mobile widths, in light and dark themes. Skips cleanly
  where the browser tool is absent (CI), where structural guard T-053
  still protects the known regression.

### Changed

### Fixed

- Gallery photos overflowed their figures and buried the caption of the
  figure below (a percentage height inside an auto-height figure); photos
  now size from width + aspect-ratio only. Guarded by T-053 and the
  layout suite.

### Removed

### Security

## 1.0.0 — 2026-08-03

First public release: the site is live at https://702withtheview.com.

### Added

- Initial listing site (`site/`): gallery, kitchen section (all-new GE
  suite, French-door refrigerator with icemaker on a filtered cold-water
  line), bathroom section (smart medicine cabinet with defogger/lighting/
  shelving/outlet+USB, fan with built-in light and Bluetooth speaker),
  details, Property Guide teaser, and contact sections.
- Light/dark theming: follows the device default, labeled toggle override,
  choice persisted, no wrong-theme flash (modeled on gentletable.com).
- Community section for The Anchorage (gated, 24-hour security, pool,
  tennis & pickleball, clubhouse & gym, boardwalk, dock space, assigned
  parking, Nautical Mile, LIRR) and researched unit facts (1 bed,
  655 sq ft, water view) with sources in the Property Manual.
- First photos: aerial water view in the gallery and four community shots
  (pool/clubhouse aerial, tennis courts, boardwalk, waterfront lawn) —
  MLS pulls serving as placeholders until final photography.
- Zero-edit photo workflow: drop `site/assets/photos/<slot>.jpg` and the
  page picks it up automatically; overwriting the file upgrades the photo.
- Contact section wired to the listing agent (Peggy Moran, Charles
  Rutenberg Realty): email button with prefilled subject, phone link.
- Scroll-reveal animations, nav scrollspy, and reduced-motion support.
- Push-to-publish deployment: GitHub Pages workflow that tests then deploys
  `site/` on every push to `main`; custom domain `702withtheview.com` with
  enforced HTTPS.
- Structural test suite (`tests/test_site.sh`, 37 checks) run locally and in CI.
- Property Manual skeleton (`docs/PROPERTY_MANUAL.md`) with researched
  facts & sources; awaiting appliance model numbers.
- Domain purchase & DNS guide (`docs/DOMAIN_SETUP.md`).
- Eric's Engineering Constitution adopted as the `constitution/` submodule
  with full governance docs and CI gates.

### Changed

- Redesigned from the first draft to a minimal, clean look: warm cream/ink
  palette, serif headings, quiet wave motif; removed emoji icons and the
  cartoon sky hero (the day/dusk toggle gave way to the site-wide theme
  toggle).

### Fixed

- Photo auto-loader probe: a detached image with `loading="lazy"` never
  fetches, so slot photos silently failed to appear; the probe now loads
  eagerly.
