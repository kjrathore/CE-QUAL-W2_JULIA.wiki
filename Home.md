# W2J Wiki

Deep-dive documentation for **W2J**, a from-scratch Julia reimplementation of
CE-QUAL-W2 (a 2D laterally-averaged hydrodynamic and water-quality reservoir model).

Start with the [repo README](https://github.com/kjrathore/CE-QUAL-W2_JULIA#readme) for
a quick overview, install steps, the architecture diagram, and package structure. Come
here for the detail that doesn't belong in a first read:

- **[Module Status](Module-Status)** — every module's originating Fortran file, porting
  tier, and an honest account of what's real vs. a placeholder. Read this before relying
  on any specific module.
- **[Progress Tracker](Progress-Tracker)** — chronological log of what's been built,
  validated, and found broken along the way. The project's changelog.
- **[Tools](Tools)** — the standalone `xlsx_to_yaml` converter and `review_config`
  preprocessor-check port, including how row classification works and what's been
  validated against the real Detroit workbook.

Session-to-session working notes (what changed, why, and what's next) live in
[`CLAUDE.md`](https://github.com/kjrathore/CE-QUAL-W2_JULIA/blob/main/CLAUDE.md) at the
repo root, not here — that file is the continuity layer for AI-assisted sessions on this
project and updates every session.
