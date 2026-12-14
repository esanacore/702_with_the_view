# CLAUDE.md

This repository follows Eric's Engineering Constitution.

## What This Repo Is

The listing website for the "702 with the View" rental apartment, plus its
resident-facing Property Manual. Static HTML/CSS/JS in `site/`, no build
step, no runtime dependencies. Publishing is push-to-deploy: every push to
`main` triggers `.github/workflows/deploy-pages.yml`, which runs
`tests/test_site.sh` and deploys `site/` to GitHub Pages.

## Required Reading

Before making changes, read:

- `constitution/CONSTITUTION.md`
- `constitution/AI_WORKFLOW.md`
- `constitution/TESTING.md`
- `constitution/DOCUMENTATION.md`
- `constitution/SECURITY.md`
- `constitution/CODE_STYLE.md`
- `README.md`
- `TODO.md`
- `CHANGELOG.md`
- `docs/MEMORY.md`
- `docs/sessions/README.md` — the session-log index, newest rows; search the log for the task's topic and read matching summaries on demand

## Branching

The owner pushes directly to `main` — this is a single-maintainer repo and
push-to-publish is the intended workflow. The deploy workflow runs the test
suite before publishing, so a broken push does not take the live site down
(the previous deployment stays up if tests fail).

## Project-Specific Rules

- `site/` must stay dependency-free: no CDNs, no external fonts, no
  package.json. `tests/test_site.sh` T-052 enforces this.
- Photo placeholders are keyed by `data-slot`; keep
  `site/assets/photos/README.md`'s slot table in sync with `index.html`
  (T-042 enforces this).
- Real-world facts on the page (rent, dates, contact info, model numbers)
  are the owner's to provide — leave clearly-marked TBD placeholders rather
  than inventing values.
- Appliance/fixture model numbers and manuals belong in
  `docs/PROPERTY_MANUAL.md`, not in page copy.

## Completion Checklist

Before completing work:

- Confirm the requested change is implemented.
- Run `bash tests/test_site.sh` and keep it green; add tests for new behavior.
- Update requirements traceability (`docs/REQUIREMENTS_TRACEABILITY.md`).
- Update documentation when needed (including `docs/PROPERTY_MANUAL.md`).
- Update TODO.md with discovered or completed work.
- Update CHANGELOG.md for user-facing changes.
- Consider security impact.
- Propose new learnings for `docs/MEMORY.md`.
- Keep the demo page current — when a change alters user-facing behavior and the repository has a `demo.html`, update it in the same change; a demo still showing the old behavior is an incomplete change (`constitution/DOCUMENTATION.md`, "Demo Page").
- Keep the drawings current — every repository carries a patent-style plate (`docs/drawings/plate.svg`) with a numbered key in `docs/drawings/README.md`, and a repository with a physical component also carries a dimensioned drawing set generated from its CAD; when a change alters what they show, update them in the same change (`constitution/DOCUMENTATION.md`, "Drawings").
- Consult and extend the session log — before planning, read the newest rows of `docs/sessions/README.md` and search `docs/sessions/` for earlier sessions on the same topic (`bash constitution/scripts/find_sessions.sh <keyword>`), reading the ones that match; before completing non-trivial work, add this session's summary there (request, context, decisions, discoveries, outcome — a summary, never a transcript, and never a secret) and list it in the index (`constitution/AI_WORKFLOW.md`, "Session Summaries").
- Clear or archive `docs/SESSION_PLAN.md`.
- Summarize changes and verification.
