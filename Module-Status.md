# Module Status

Every module's originating Fortran file, porting tier, and status. See
[Home](Home) for how this fits with the rest of the docs.

## Module → Fortran Source Map

| W2J module | Originating Fortran file(s) | Porting tier | Status |
|---|---|---|---|
| `Core/State.jl` | `w2modules.F90` | Foundation | **Implemented** (grown as later modules need fields) |
| `Core/Grid.jl` | `waterbody.f90:36-42` (branch-linkage lookup pattern, not the full ENTRY points) | Foundation | **Implemented + validated** against real Detroit topology |
| `Core/InitGeometry.jl` | `init-geom.F90` + `init.F90:205-249,415-418` | Foundation | **Implemented + validated** against real Detroit data (see below) |
| `Core/Parallel.jl` | (new — no Fortran analogue) | Foundation | **Implemented + validated** — size-thresholded `parallel_foreach` |
| `Solvers/Tridiagonal.jl` | `TRIDIAG` (called from `az.f90`, `w2_4_win.f90`) | Foundation | **Implemented + validated** (200 randomized cases + 1 fixed case, cross-checked against a literal `TRIDIAG` transcription and Julia's dense solver) |
| `Hydrodynamics/Density.jl` | `density.f90` | Foundation | **Implemented + validated** against known physical reference values |
| `Hydrodynamics/FreeSurface.jl` | `w2_4_win.f90` (free-surface/momentum block, :879-1327) | Foundation | **Implemented, REDUCED PHYSICS, validated** — see below |
| `Hydrodynamics/Transport.jl` | `transport.f90` (explicit advection) + `temperature.F90`/`wqconstituents.F90` (implicit diffusion assembly+solve) | Tier 0 | **Implemented, REDUCED PHYSICS (UPWIND only), validated** — see below |
| `Hydrodynamics/Waterbody.jl` | `waterbody.f90` | Tier 0 | Stub |
| `Hydrodynamics/Turbulence.jl` | `az.f90` | Tier 2 | Stub |
| `Hydrodynamics/Structures.jl` | `gate-spill-pipe.f90`, `withdrawal.f90` | Tier 1 | Stub |
| `WaterQuality/RateMultipliers.jl` | `water-quality.f90` (`TEMPERATURE_RATES` entry) | Tier 1 | Skeleton, formulas confirmed |
| `WaterQuality/Kinetics.jl` + `Constituents/` | `water-quality.f90` (~70 entries) | Tier 1 | Stub |
| `IO/InputReader.jl` | `input.F90` | Tier 2 | **Implemented + validated** (Phase A + `allocate_geometry!` + initial-condition block: `T2I`/`ICEI`/`WTYPEC`/`GRIDC`) |
| `IO/BathymetryReader.jl` | `input.F90` (bathymetry read, `$`-format) | Tier 2 | **Implemented + validated** against real `bth1.csv` |
| `IO/OutputWriter.jl` | `output.f90`, `outputa2w2tools.F90`, `outputinitw2tools.F90` | — | **Implemented, first-cut** — per-segment TSR CSV, reduced columns (JDAY/DLT/ELWS/U only — see below) |
| `Plotting/LongitudinalProfile.jl` | n/a (debugging tool) | — | **Implemented + runtime-verified** end-to-end against Detroit data |
| `Simulation.jl` | `w2_4_win.f90` | Tier 3 (file) / Foundation (skeleton role) | **Implemented, first-cut** — fixed-DLT zero-flow driver (`run_zero_flow_sanity_check!`), see below |

## What's Actually Implemented vs. What's a Placeholder

Be precise about this so nothing gets mistaken for working code.

### `Solvers/Tridiagonal.jl`

Real Thomas algorithm + threaded batch dispatch, written out fully and **validated**:
cross-checked against Julia's dense `\` solver AND a literal transcription of the real
`TRIDIAG` subroutine (transport.f90:572-593) over 200 randomized diagonally-dominant
systems plus one hand-verified fixed case (see `test/runtests.jl`).

### `Core/InitGeometry.jl`

Ports `init-geom.F90` (641 lines): layer elevations `EL(K,I)`, top/bottom active layers
`KTI`/`KTWB`/`KB`, cell volumes/depths/areas, and the branch boundary-condition flags it
depends on from `init.F90`. **Validated** against real Detroit data: `EL[KMX,:] ==
ELBOT`, `KB` matches the documented range, volumes are finite and non-negative, and the
model's own "upstream active segment" logic (`CUS`) correctly detects that branch 1's
segments 2-5 are dry at the Jan-1 drawdown pool while segments 6-11 near the dam stay wet
— a real, physically-sensible edge case this session initially mistook for a bug before
checking directly (see `Core/InitGeometry.jl`'s module docstring for the full deferral
list: RESTART_IN, TRAPEZOIDAL grids, `w2_constriction.csv`, and — the one real accuracy
gap, not just a skip — an **approximated** cross-branch boundary-width interpolation
that copies the adjacent branch's column instead of the real elevation-matched
interpolation).

This also resolves the `H(K,JW)` shape question flagged in `CLAUDE.md`: `geom.H` is now
populated as `KMX x IMX` (broadcast per waterbody across its segments), matching every
other geometry array, rather than the raw Fortran's `KMX x NWB`.

### `Core/Grid.jl`

`BranchNetwork` + `build_branch_network`, a one-time precomputation of the
branch-to-branch/branch-to-waterbody connectivity lookup that otherwise gets re-derived
via `findfirst` at the top of nearly every `waterbody.f90` ENTRY point (confirmed by
reading `UPSTREAM_VELOCITY`, `waterbody.f90:36-42` — the same "find JJB, then find JJW"
pattern). `Core/InitGeometry.jl`'s `compute_bottom_layers!` was refactored to use it
instead of its own inline copy of the same search. **Validated** against real Detroit
topology: branches 2-4 correctly resolve to branch 1 as their downstream connection at
segments 9/10/11, branch 1 correctly resolves to no downstream branch (external, at the
dam), and no branch has an internal upstream connection (`UHS` all 0 for Detroit). Scope
note: this file owns the *static* topology query only — the actual per-timestep
boundary-value interpolation those `waterbody.f90` ENTRY points do
(velocity/elevation/constituent profiles across a junction) is
`Hydrodynamics/Waterbody.jl`'s job, still a stub.

Also added `branch_processing_order` — a Kahn's-algorithm topological sort answering the
"Free-surface elevation solve" open question in `CLAUDE.md`: tracing
`w2_4_win.f90:896-1050` confirmed the free-surface solve is sequential across connected
branches (branch JB's tridiagonal boundary term pulls `Z(UHS(JB))`/`Z(DHS(JB))` from a
*different*, already-solved branch within the same timestep), not parallel like the
TKE/momentum `TRIDIAG`. **Validated for generality, not just Detroit**: Detroit's
branches happen to already be numbered downstream-to-upstream, so matching `[1,2,3,4]`
alone wouldn't prove the algorithm is doing real topological work rather than just
returning stored order — also tested against a synthetic *reversed*-numbering topology
(branch 4 is the true downstream/terminal branch; branches 1-3 all connect into it) and
confirmed branch 4 is still correctly ordered first despite its highest number (see
`test/runtests.jl`).

`branch_processing_tiers` extends this: the same dependency graph, but returning each
round's "ready" set as its own group rather than flattening them, so branches with no
same-tier dependency on each other can run under `Threads.@threads` — see
`Hydrodynamics/FreeSurface.jl` below.

### `Hydrodynamics/Density.jl`

`density()`, the water equation of state (`density.f90`, a clean self-contained 27-line
function, chosen as the next concrete step after tracing showed the free-surface+
momentum solve itself isn't separable — see `CLAUDE.md` "MVP hydrodynamic run"). Ported
with EXPLICIT `fresh_water`/`salt_water`/`susp_solids` boolean arguments instead of the
real Fortran's implicit `USE GLOBAL, ONLY:JW` shared-state read (`CLAUDE.md`
"Architecture decisions" #4). **Validated** against known physical reference points, not
just internal consistency: fresh water's density maximum at 4 degC (~999.97 kg/m^3), and
values at 0/20/25 degC, all matching standard textbook figures to 3 decimal places.

Getting the real `FRESH_WATER(JW)`/`SALT_WATER(JW)` flags right required tracing one
level deeper than expected: they depend on `WTYPEC` (now read by `InputReader.jl`'s new
initial-condition block) AND the global `CONSTITUENTS` flag (from `CCC`) AND
`CAC(NTDS)` (is TDS itself active) — both Tier 1, not read into structs yet. Rather than
default those two to `true` (which would silently diverge from the real model for any
control file with water quality off or TDS untracked), `Core/InitGeometry.jl`'s
`compute_water_type_flags!` takes them as REQUIRED explicit keyword arguments, and is
deliberately NOT called automatically by `init_geometry!` for that reason.

Also (same investigation): `Core/InitGeometry.jl`'s previously-assumed-false
`TRAPEZOIDAL(JW)` is now read for real (`GRIDC`, no Tier-1 dependency, unlike
`FRESH_WATER`/`SALT_WATER`) and `compute_areas_volumes!` now ERRORS loudly (proven by a
test that flips Detroit's own real, non-TRAP flag to force the guard to fire) instead of
silently computing wrong RECT-formula areas for a TRAP-gridded waterbody.

### `Hydrodynamics/FreeSurface.jl`

Traced directly from `w2_4_win.f90` (an `INTEGER FUNCTION`, not a separable
`SUBROUTINE` like `init-geom.F90`), confirming the free-surface elevation solve is
genuinely sequential across connected branches (see `Core/Grid.jl`'s
`branch_processing_order` above). Confirmed with the user (2026-08-12) as **REDUCED
PHYSICS BY DELIBERATE CHOICE**, not a faithful full port:

- REAL: density (`RHO`), hydrostatic pressure (`P`), gravity/channel-slope (`GRAV`), the
  horizontal pressure gradient (`HPG`, though HDG/HPG are merged into one computation
  rather than kept as the two separate old/new-geometry passes the real source uses),
  the implicit free-surface tridiagonal solve itself (including real branch-to-branch
  sequencing and `DH_INTERNAL`/`UH_INTERNAL` boundary coupling), and the explicit
  velocity update.
- STUBBED AND FLAGGED (not silently omitted): bottom/wind shear (`SB`/`ST`, needs
  `Turbulence.jl` + meteorology IO), advection/dispersion of momentum (`ADMX`/`ADMZ`/
  `DM`, real formulas exist but are 0 whenever `U=0` anyway — port before trusting
  nonzero-inflow runs), the dam-flow/reciprocal-head-flow branch case (unreachable for
  Detroit), and the implicit vertical-eddy-viscosity correction step (needs
  `Turbulence.jl`).

**Validated**: a real bug was found and fixed along the way — `input.F90:2265,2275`'s
`H2(:,I) = H(:,JW)` baseline copy (every layer, not just the top active layer) was never
ported into `BathymetryReader.jl`, leaving `geom.H2` zero below the top layer and
causing `0.0/0.0` NaNs in the velocity update; fixed in `Core/InitGeometry.jl`'s
`allocate_init_geometry!` (`geom.H2 = copy(geom.H)`, since `geom.H` is already populated
by the time that function runs). This also revealed the earlier `VOL` test was too weak
(finite-and-non-negative passes trivially for all-zero) — strengthened to assert nonzero
volume below the top layer. Post-fix, `test/runtests.jl`'s zero-flow sanity check
confirms water surface elevation and velocity stay bit-for-bit stable (`< 1e-9` drift)
over 5 timesteps against real Detroit data — a real test of the tridiagonal assembly and
branch sequencing (a bug in branch ordering or the `BHRHO`/`A`/`V`/`C` coefficients
would show up as drift or NaN), not a tautology.

**Parallel processing (2026-08-14)**: `Core/Grid.jl` gained `branch_processing_tiers` —
the same Kahn's-algorithm dependency graph `branch_processing_order` already built, but
returning each round's "ready" set as its own group rather than flattening them.
Branches within one tier have no dependency on each other by construction, so
`solve_free_surface!`'s per-branch body (pulled out into `solve_branch_free_surface!`)
now runs under `Threads.@threads for jb in tier`, one tier at a time (each tier's
`Threads.@threads` loop is an implicit barrier, so a later tier's cross-branch boundary
read always sees the earlier tier's fully-updated `Z`/`ELWS`) — for Detroit, branches
2-4 (tier 2, all depending only on branch 1) genuinely run concurrently, not a
hypothetical. Every per-column computation in this file
(`compute_density_field!`/`compute_pressure_field!`/`compute_gravity_term!`/
`compute_pressure_gradient!`/`update_velocities!`) is threaded over segments too — each
column only ever writes its own data, embarrassingly parallel. **Validated, not just
"should be correct"**: full test suite (484/484) passes at both `--threads=1` and
`--threads=4`; a 20-timestep `hydrodynamic_step!` run against real Detroit data produces
**bit-identical** `ELWS`/`U` output at both thread counts (proof of no data race, not
just that looser sanity checks still pass).

**Regression found + fixed, same day**: correctness was validated but wall-clock time
hadn't been — benchmarking showed the naive threading above made Detroit's
`hydrodynamic_step!` SLOWER as thread count went up (0.136ms/step at 1 thread,
0.484ms/step at 8 threads), because Detroit's grid is small (IMX=31, 1-4 branches) and
`Threads.@threads`'s own spawn/scheduling overhead exceeds the actual per-column work at
that size. Fixed via `Core/Parallel.jl`'s `parallel_foreach(f, range)` — picks serial
vs. `Threads.@threads` PER CALL based on `length(range)` against `PARALLEL_THRESHOLD`
(empirically benchmarked at `PARALLEL_THRESHOLD = 128`: a synthetic per-column workload
shaped like `update_velocities!`'s heaviest inner-K loop showed serial winning up to
N~64-96, threaded winning from N=128 up, 3.6x by N=4096; see the file's docstring for
the full benchmark and the explicit caveat that this threshold is machine-dependent, not
a universal constant). Every `Threads.@threads` site in this file now goes through
`parallel_foreach` instead. Post-fix: Detroit (never crossing 128 columns in any of
these loops) now runs every one of them serially and performs at ~0.10-0.20ms/step
regardless of thread count — the regression is gone — while a larger reservoir's bigger
grid would cross the threshold and thread automatically, no code change needed either
way. Re-validated: bit-identical output re-confirmed post-fix; full suite now 494/494
(added a `Core/Parallel: parallel_foreach` unit test exercising both code paths
deterministically via a `threshold` override, plus a 2000-step long-run stability
test). Also ran a full simulated year for Detroit (26,208 steps, `TMSTRT=1` to
`TMEND=365` at `DLTMAX=1200s`) — completes in ~2.7s, stays stable long-term (max `ELWS`
drift `1.16e-10` over the whole run, not slow divergence) at both 1 and 4 threads. **Not
yet done**: a larger-grid demonstration that parallelism delivers a real speedup (not
just avoids a slowdown) — only the isolated per-column benchmark used to derive
`PARALLEL_THRESHOLD` shows that; no full synthetic large-reservoir run yet.

### `Simulation.jl` / `IO/OutputWriter.jl`

`run_zero_flow_sanity_check!` ties `init_geometry!` → `hydrodynamic_step!` → per-step
TSR CSV output into one runnable driver. First-cut scope, matching `FreeSurface.jl`: ONE
fixed `dlt = tc.DLTMAX[1]` for the whole run (the real adaptive DLTF/DLTMIN/DLTD
breakpoint machinery isn't ported — fine for a reduced-physics zero-flow run, wrong once
real forcing is added), no boundary-condition IO (Tier 1, not built), no
kinetics/constituent transport. `OutputWriter.jl`'s TSR files follow the real
per-segment naming convention (`outputinitw2tools.F90:984-1057`, `<base>_seg<N>.csv`)
but only emit the columns this port actually computes (`JDAY,DLT(s),ELWS(m),U(ms-1)`) —
`T2`/`Q`/`SRON`/`EXT`/etc are real TSR columns, deliberately absent rather than written
as fabricated zeros. **Validated** end-to-end against real Detroit data
(`test/runtests.jl`): runs 5 steps, writes real CSVs for one representative segment per
branch, confirms stable ELWS and zero U in the written output itself (not just
in-memory state).

### `Hydrodynamics/Transport.jl`

First-cut temperature + generic-constituent transport (2026-08-15), motivated by the
density-speed discussion (real per-cell `RHO(K,I)` needs real per-cell temperature,
which needs transport). Scope confirmed with user: UPWIND advection only (not the full
QUICKEST/ULTIMATE 3rd-order scheme in `transport.f90`), and both temperature AND one
generic constituent from the start.

**Correcting an initial wrong assumption**: `transport.f90` does NOT itself update
concentrations — its four `ENTRY` points only compute explicit advective/dispersive
flux terms (`ADX`/`ADZ`); the real caller, confirmed by reading `temperature.F90`
directly, builds the implicit `AT`/`CT`/`VT`/`DT` vertical-diffusion tridiagonal system
and solves it. `wqconstituents.F90` does the same for generic constituents and —
confirmed by reading it, not assumed — does NOT recompute `AT`/`CT`/`VT`, reusing
whatever `temperature.F90` last computed in the same timestep; `constituent_transport!`
replicates this real sequencing dependency (must be called after
`temperature_transport!`). Reuses `thomas_solve!` (this project's shared primitive)
instead of the inlined Thomas algorithm the Fortran source repeats at 3 call sites.
`THETA`/`UPWIND`/`ULTIMATE` added to `W2Geometry` as Tier-1 gaps requiring explicit
caller-set values (same discipline as `FRESH_WATER`/`SALT_WATER`) — errors loudly rather
than silently running wrong physics if `ULTIMATE[jw]` is true.

**Two real bugs found and fixed via a heat-conservation validation check** (not
hypothetical): `geom.BB` is genuinely nonzero both above the current top active layer
and at the bottom active layer's own lakebed-interface row (raw bathymetry width,
independent of where the model currently truncates the column). A naive uniform `DZ`
fill (reduced-physics stand-in for `Turbulence.jl`) spuriously coupled the top/bottom
active layers to phantom cells above the surface and below the bed, leaking heat —
fixed in two rounds (bound to `KTWB:KMX`, then to `KTWB:KB[i]-1`, excluding the
lakebed-interface row itself). Post-fix: full-domain single-step heat conservation to
machine precision (`~1e-16` relative), 3000-step conservation to `~1e-13` relative, and
a sharp step-function temperature profile smooths exactly as physical diffusion should
(std `7.6 -> 0.0002`, converging to the volume-weighted mean). Same class of gap as
`FreeSurface.jl`'s `H2` baseline-copy bug — a real accuracy issue in how far
`InitGeometry.jl`'s arrays extend past the active-layer boundary, worth watching for in
future modules too.

**Not done**: `W` (vertical velocity, not traced/ported), real `DZ`/`DX` from
`Turbulence.jl`/Tier-1 `DXI` IO, ULTIMATE/QUICKEST advection, and wiring into
`Simulation.jl`'s driver loop (validated standalone only so far, not yet part of
`hydrodynamic_step!`).

### `WaterQuality/RateMultipliers.jl`

Formulas are direct transcriptions from the confirmed Fortran trace (not guessed), but
the function itself is a stub because `LAM1`'s own derivation was never traced (flagged
honestly in the file).

### Everything else

Docstrings only, describing what each piece corresponds to, its confirmed/unconfirmed
findings so far, and what needs to happen before real code goes in. Treat these as a
map, not an implementation.
