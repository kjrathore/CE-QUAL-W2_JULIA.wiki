# Tools

Two standalone scripts, each with its own `Project.toml` so the runtime `W2J` package
doesn't carry their dependencies. See [Home](Home) for how this fits with the rest of
the docs.

## Excel → YAML conversion (`tools/xlsx_to_yaml/convert.jl`)

The real source of truth for a CE-QUAL-W2 run is the `.xlsm` control-file workbook, not
`w2_con.csv` — the CSV is exported *from* the Excel sheet, and `w2_con.csv`'s
row-position-only format (no self-describing labels) is exactly why `IO/InputReader.jl`
could only safely cover Phase A (rows 1-62 of 919) without risking a silent row-count
mismatch. The Excel workbook's "w2_con.csv" sheet, by contrast, already carries real
structure in columns B (a section title or "VARNAME - description" label) and C onward
(either data or column headers) — column A is pure commentary the workbook itself flags
as not written to the real CSV.

`tools/xlsx_to_yaml/convert.jl` exploits that structure to emit a single,
human-editable, commented `w2_config.yaml`. It is a **standalone script**, not part of
the `W2J` package — it has its own `Project.toml` (just `XLSX.jl`) so the runtime
package doesn't carry a spreadsheet-reading dependency. Run it with:

```
cd W2J/tools/xlsx_to_yaml
julia --project=. -e "using Pkg; Pkg.instantiate()"   # first time only
julia --project=. convert.jl <path-to-.xlsm> <output.yaml>   # both args optional, default to Detroit
```

### How it classifies rows

(see the module docstring in `convert.jl` for full detail)

A row is a header ONLY when it immediately follows a blank-separator row (column B
missing, column C a lone space) — confirmed as a hard invariant across the entire
Detroit workbook. From there: a repeated token ("DLTD","DLTD",...) is a Fortran array; a
run of generic per-instance tokens ("WB1","WB2",...,"PIPE1",...) is an entity block,
consumed field-row-by-field-row (key from column B, values from column C on) until the
next blank separator; anything else is disambiguated by *lookahead* — exactly one
following data row means a dimension-scalar block (header names N fields, that one row
supplies N values 1:1), more than one means a vertical field block (same
field-row-by-field-row consumption, just not entity-shaped). Anything the script can't
confidently classify is preserved verbatim under `_raw_unclassified` (row number +
cells) rather than dropped or guessed at.

**Validated against the real Detroit workbook**: dimensions, `US`/`DS`/`BS`/`BE`/`JBDN`,
branch grid, waterbody location, structures, withdrawals, and every file-name block
round-trip correctly through a real YAML parser (`YAML.jl`) and match the values in
"Validated values for Detroit" in `CLAUDE.md`.

### `CST` / `CST DERI` constituent tables

Given a dedicated special case (`emit_cst_block!`), since they don't fit the general
column-B-is-the-key convention — `CST`'s row identity sits in column B as a bare row
*index integer* (constituent code is column C), while `CST DERI`'s column B is blank
entirely (its short name is the first column-C token, same alignment as its header row
— these two tables are NOT shaped the same way, confirmed by direct inspection, not
assumed). Per constituent, keyed by its **short name** (`CNAME2`/`CDNAME2`, e.g. `TDS`),
with `CNAME`/`CDNAME` (the long name) kept as `long_name`, `CAC` as `active`,
`CMULT`/`CDMULT` as `multiplier`, and the remaining columns grouped and sliced to the
*actual* `NWB`/`NBR`/`NTR` counts (captured earlier in the same conversion pass, from
the "GRID/NPROC/CLOSE DIALOG BOX" and "IN/OUTFLOW" dimension blocks) rather than the
header's own placeholder-column width — confirmed against
`W2manual455_Part3_InputOutputFiles_rev1.pdf` pp.156-157 (CST) and p.139 (CST DERI).

This also caught a real bug in the general converter: a stray bare-integer annotation
row (row 400 in the Detroit workbook, left over from an Excel formula) was not a valid
blank-separator OR a valid field row, and was silently merging the entire CST table into
the *preceding* entity block until `ends_block` was added to treat any non-blank,
non-string column B as a block terminator too.

### Duplicate-key bug (fixed)

The periphyton/epiphyton-group block (`EPIC`/`EPRC`) had rows repeating the same
extracted key in an *interleaved* pattern (EPIC, EPRC, EPIC, EPRC, ...), which the
original "merge only *consecutive* same-key rows" logic didn't catch. Investigating (via
`review_config.jl` surfacing the warnings during a normal run, not a dedicated audit)
found this was one instance of a broader pattern, not a one-off: `SPILLWAYS`' upstream
and downstream SPECIFY-elevation fields are BOTH labeled `ETUSP`/`EBUSP` in the source
workbook (rows 201 and 206 — the downstream one should logically be `ETDSP` to match the
`KTDSP`/`KBDSP` naming two rows later, but the workbook itself has the mislabel, not
just our extraction), and `GENERIC CONSTITUENT`'s `CGS` is reused for two unrelated
fields ("Settling rate" and "Gas transfer saturation concentration", with
`CGLDK`/`CGKLF` sitting between the two `CGS` rows). `emit_vertical_fields!` now groups
by key across the *whole* block (preserving first-occurrence order) instead of only
merging adjacent rows — catches all three cases in one pass, confirmed by inspecting
each one directly rather than assumed. Re-running `review_config.jl` against the
regenerated `w2_config.yaml` shows **zero** duplicate-key warnings now (down from 3
known instances, ~30-something affected rows total).

`W2J`'s `InputReader.jl` does NOT yet read `w2_config.yaml` — this script only produces
the file. Pointing `InputReader.jl` at YAML instead of `w2_con.csv` is future work.

### Other sections with prior-value-dependent column counts

Entity blocks (WBn/BRn/PIPEn/...) are safe by construction — `trimmed()` only reads as
many columns as the workbook actually populated, which already matches the real
NWB/NBR/etc. counts (Excel authored it that way), so there's no separate count to get
wrong. CST/CST DERI needed special-casing specifically because their row *identity* (not
just column count) doesn't follow the column-B-is-a-label convention every other block
uses — that's what to check for before trusting a newly-encountered section, not column
count by itself.

---

## Preprocessor checks ported (`tools/review_config/review_config.jl`)

The reference CE-QUAL-W2 preprocessor,
`v455/preprocessor_422/preprocessor_4.22/pre_ivf_422.f90` (13,725 lines), validates a
control file before a run. It is NOT a small set of checks — reconnaissance (via
`Grep`, never a full read of the file) found **~1,174 distinct validation sites**
(`CALL ERRORS`/`CALL WARNINGS`, each paired with a `WRITE(ERR,...)`/`WRITE(WRN,...)`
message), spread across nearly every input section: dimensions, branch/grid geometry,
bathymetry, structures, withdrawals, gates, pipes, meteorology, kinetics rate
coefficients, output control, and more. Porting all of them is a multi-session effort,
not a single pass.

`tools/review_config/review_config.jl` (own `Project.toml`, just `YAML.jl`) ports a
**deliberately scoped first subset** — only the sections `InputReader.jl` /
`xlsx_to_yaml/convert.jl` already produce data for. It reads `w2_config.yaml` and runs:

- **Dimensions/NPROC/CLOSEC** (pre_ivf_422.f90:3499-3512): NPROC range, CLOSEC ON/OFF.
- **Branch & grid geometry** (2794-2820, 3306-3335, 3489-3494, 8417-8427): BS/BE sum vs
  NBR, US(1)=2, inter-branch inactive-segment spacing, DS(last)+1=IMX, SLOPE>=SLOPEC,
  UHS/DHS validity, JBDN within its own waterbody's branch range.
- **Outlet structures** (8896-8969): NSTR=0 with an external downstream boundary is a
  warning, NSTR>0 without one is an error, KTSTR/KBSTR ordering, SINKC must be
  LINE/POINT, WSTR>0 when SINKC=LINE.
- **Pipes** (8976-9119): WPI/DLXPI/FPI/FMINPI range checks, PUPIC/PDPIC/LATPIC/DYNPIPE
  enum validity, KTUPI/KTDPI vs KBUPI/KBDPI ordering (downstream fields only checked
  when IDPI != 0, matching the Fortran guard).
- **Withdrawals** (9931-9968): IWD must not sit on a branch boundary segment, KTWD>=2,
  KTWD<=KBWD.
- **Tributaries** (9976-10010): PTRC enum validity, ITR must fall within some branch's
  active segment range, ELTRT>=ELTRB when PTRC=SPECIFY.
- **CST constituent activation** (10383-10443): CAC/CPRWBC must be ON/OFF, initial
  concentration < -2 is an error, initial concentration = 0 while active is a warning
  (exempting age/residence-time tracers — see the exemption-logic note in the file; this
  caught a real bug where the exemption checked only the short name and missed
  `Gen1`/"Water age, days", which the Fortran source's own equivalent check would
  exempt).

**Grid-elevation-dependent checks are deliberately skipped** — a large fraction of the
structures/pipes/withdrawals/tributaries checks in the Fortran source compare against
`EL(K,I)` (computed layer elevation) and `KB(I)` (bottom active layer), both of which
come from the geometry solve in `init-geom.F90`. Only checks that need nothing beyond
the raw control-file values are ported; each function's docstring in `review_config.jl`
says exactly which checks were left out and why.

Run with `julia --project=. review_config.jl [path-to-w2_config.yaml] [path-to-log]`.
Prints the report to stdout AND writes the identical text to a log file (default
`<yaml_path's directory>/Outputs/reviewed.log`, e.g.
`DetroitReservoir/Outputs/reviewed.log` — matching the project's existing `Outputs/`
convention from `LongitudinalProfile.jl`) so the run is a durable, revisitable artifact,
not just terminal scrollback. Against the real Detroit `w2_config.yaml`: **0 errors, 1
warning** (`ISS1` starts at zero concentration while active — a legitimate, expected
warning, not a bug). Sanity-checked by mutating a copy of the config in-memory (bad
`SINKC`, `KTWD`>`KBWD`, out-of-grid `ITR`) and confirming all three fire correctly — a
clean run isn't proof the checks aren't dead code.

Also fixed a real bug found while expanding scope: YAML `null` parses to Julia
`nothing`, and `string(nothing)` is the literal text `"nothing"` — unguarded string
checks (e.g. on `PUPIC`/`DYNPIPE` for the `PIPES` section, all null when `NPI=0`) were
treating that as real, invalid data and raising false-positive errors. Fixed via a
single `str_or_empty` helper used by every string-valued check now, rather than
patching each site ad hoc.

**A clean run of this script does not mean the control file is fully valid** — roughly
1,100 more checks from the reference preprocessor (gates, meteorology, kinetics rate
coefficients, output control, and the grid-elevation-dependent checks noted above) are
not ported yet. Each check in `review_config.jl` cites its source line range in
`pre_ivf_422.f90` so it can be independently verified or used as a starting point to add
more.
