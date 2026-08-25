# Progress Tracker

Chronological log of what's been built, validated, and found broken along the way. See
[Home](Home) for how this fits with the rest of the docs, and
[Module Status](Module-Status) for a status view organized by module instead of by time.

- [x] Fortran call-graph / dependency audit complete (see `CLAUDE.md`)
- [x] `ENTRY`-decomposition risk mapped for `water-quality.f90`, `transport.f90`,
      `waterbody.f90`, `heat-exchange.f90`, `time-varying-data.f90`,
      `gate-spill-pipe.f90`, `withdrawal.f90`
- [x] `TRIDIAG` confirmed Case A (independent per-segment) at both call sites
- [x] Package architecture scaffolded
- [x] IO/geometry base module wired end-to-end and runtime-verified: `read_control_file`
      → `allocate_geometry!` → `read_bathymetry!` → `plot_longitudinal_profile`, all
      against real Detroit Reservoir data, with a regression test in `test/runtests.jl`
      (11/11 passing). Fixed a real bug in `BathymetryReader.jl` along the way: the
      `$`-format row parser was calling `parse.(Float64, ...)` on the *whole*
      comma-split row (including trailing blank padding columns) before slicing to
      `n_seg`, instead of slicing first — blew up on every real Detroit row.
- [x] `thomas_solve!` validated against a known tridiagonal test case: cross-checked
      against a literal transcription of the real `TRIDIAG` subroutine
      (transport.f90:572-593) and Julia's dense solver, 200 randomized cases + 1 fixed
      case (see `test/runtests.jl`)
- [x] `init-geom.F90` ported (`Core/InitGeometry.jl`): `EL`/`KTI`/`KTWB`/`KB`/`VOL`/
      `DEPTHB`/`DEPTHM`/areas, plus the `init.F90` boundary-condition flags and
      `ALPHA`/`SINA`/`COSA` it depends on. Validated against real Detroit data. Resolves
      the `H(K,JW)` shape question below. Known deferrals (RESTART_IN, trapezoidal
      grids, `w2_constriction.csv`, JBTR/JBWD, and an **approximated** cross-branch
      boundary-width interpolation) are documented in the file's module docstring — see
      [Module Status](Module-Status).
- [x] `Core/Grid.jl` branch connectivity: `BranchNetwork` + `build_branch_network`,
      validated against real Detroit topology, and `Core/InitGeometry.jl` refactored to
      use it instead of its own duplicated lookup. Scope: static topology only —
      `Hydrodynamics/Waterbody.jl` (the per-timestep boundary-value interpolation) is
      still a stub.
- [x] Free-surface elevation solve sequential-dependency question: RESOLVED, confirmed
      sequential (not parallel like TKE/momentum). `Core/Grid.jl`'s
      `branch_processing_order` computes the correct per-waterbody topological order for
      any control file (validated against a synthetic reversed-numbering topology, not
      just Detroit's already-convenient numbering).
- [x] `Hydrodynamics/Density.jl` (`density()`, water equation of state) implemented +
      validated against known physical reference values (4degC density maximum, 0/20/25
      degC points). `InputReader.jl` extended to read the initial-condition block
      (`T2I`/`ICEI`/`WTYPEC`/`GRIDC`); `Core/InitGeometry.jl`'s `TRAPEZOIDAL(JW)` now
      read for real instead of assumed false, and `compute_areas_volumes!` errors loudly
      (test-proven) rather than silently computing wrong areas for a TRAP grid.
      `FRESH_WATER`/`SALT_WATER` require explicit `constituents`/`tds_active` args
      (their real Fortran dependencies, not yet read into structs) rather than being
      defaulted to `true`.
- [x] Free-surface + momentum solve implemented (`Hydrodynamics/FreeSurface.jl`),
      REDUCED PHYSICS by deliberate choice (confirmed with user, 2026-08-12): real
      density/pressure/gravity/pressure-gradient/tridiagonal-solve/branch-sequencing/
      velocity-update; shear/advection/dispersion/dam-flow/vertical-eddy-viscosity
      explicitly zeroed and flagged (need `Turbulence.jl` + meteorology IO, not built).
      Found + fixed a real bug along the way: `input.F90:2265,2275`'s `H2(:,I)=H(:,JW)`
      baseline copy was never ported, causing `0.0/0.0` NaNs in the velocity update —
      fixed in `Core/InitGeometry.jl`.
- [x] `Simulation.jl` first-cut driver (`run_zero_flow_sanity_check!`) + `IO/
      OutputWriter.jl` first-cut TSR CSV writer implemented and validated end-to-end
      against real Detroit data: 5-step zero-boundary-flow run produces real per-segment
      TSR CSVs showing a stable water surface (`< 1e-9` drift) and zero velocity. Fixed
      `dlt`, no boundary-condition IO, no kinetics. **This is the "first cut running and
      getting TSR outputs for Detroit" milestone the user asked for (2026-08-13).**
- [x] Parallel processing (`Threads.@threads` over segments/cells) — **DONE (first
      pass), 2026-08-14**, per user's explicit "then next is to prepare for parallel
      processing" (2026-08-13). `Core/Grid.jl` gained `branch_processing_tiers` (groups
      dependency-independent branches instead of flattening to one order);
      `Hydrodynamics/FreeSurface.jl`'s `solve_free_surface!` now threads branches
      within a tier (tiers still run in strict order) and every per-column computation
      (density/pressure/gravity/pressure-gradient/velocity-update) is threaded over
      segments. Validated: full suite (484/484) passes at `--threads=1` and
      `--threads=4`; a 20-step run against real Detroit data is bit-identical at both
      thread counts.
- [x] **Threading regression found + fixed, same day (2026-08-14)** — user asked
      whether wall-clock time (not just correctness) had been tested; it hadn't.
      Benchmarked and found naive threading made Detroit's `hydrodynamic_step!` SLOWER
      as thread count went up (0.136ms/step @ 1 thread -> 0.484ms/step @ 8 threads) —
      Detroit's grid (IMX=31) is too small for `Threads.@threads`'s own overhead to pay
      for itself. Fixed via `Core/Parallel.jl`'s `parallel_foreach`, which picks
      serial-vs-threaded per call against an empirically benchmarked
      `PARALLEL_THRESHOLD = 128`. Post-fix: Detroit runs every loop serially and
      performs at ~0.10-0.20ms/step regardless of thread count (regression gone); a
      larger reservoir crossing the threshold would thread automatically, no code
      change needed. Also ran a full simulated year (26,208 steps) — stable long-term
      (`ELWS` drift `1.16e-10`, not divergence) at both 1 and 4 threads, ~2.7s total.
      Suite now 494/494 (added `Core/Parallel: parallel_foreach` unit test + a 2000-step
      long-run stability test). **Still open**: no demonstration yet that a
      large-enough grid actually gets FASTER under threading end-to-end (only the
      isolated benchmark used to derive the threshold shows that in principle).
- [ ] **Allocation/GC overhead investigation — STILL PENDING, not started.** User's
      original motivation for the Julia port was speedup, and threading alone hasn't
      delivered that at Detroit's scale (see above) — the next suspected lever, not yet
      profiled or confirmed: `Hydrodynamics/FreeSurface.jl`'s `compute_density_field!`/
      `compute_pressure_field!`/`compute_gravity_term!`/`compute_pressure_gradient!` each
      allocate a fresh `zeros(Float64, kmx, imx)` (~3,600 elements for Detroit) EVERY
      timestep just to re-zero and refill it, and `solve_branch_free_surface!` allocates
      six more `IMX`-length arrays per branch per step — classic avoidable GC pressure
      in a hot per-timestep loop. Deprioritized (not abandoned) when the user redirected
      toward `Transport.jl` below — resume once that thread is done. Plan: profile first
      (`@allocated`/`--track-allocation`) to confirm this is actually the dominant cost
      before changing anything, then preallocate reusable buffers (in
      `W2Global`/`W2Geometry` or passed in) instead of guessing.
- [x] **`Hydrodynamics/Transport.jl` — first-cut temperature + generic-constituent
      transport, DONE, 2026-08-15.** Motivated by the density-speed discussion (real
      per-cell `RHO(K,I)` needs real per-cell temperature, which needs transport). Scope
      confirmed via `AskUserQuestion`: UPWIND advection only (not QUICKEST/ULTIMATE), both
      temperature AND a generic constituent from the start. Corrected an initial wrong
      assumption by reading `transport.f90` directly: it does NOT update concentrations
      itself, only computes explicit `ADX`/`ADZ` flux terms; the real implicit
      `AT`/`CT`/`VT`/`DT` assembly+solve lives in `temperature.F90`/`wqconstituents.F90`
      (confirmed generic constituents reuse `temperature.F90`'s `AT`/`CT`/`VT` rather than
      recomputing them — a real traced sequencing dependency, replicated in
      `constituent_transport!`). Reuses `thomas_solve!` instead of re-inlining Thomas's
      algorithm a third time. **Two real bugs found+fixed via a heat-conservation
      validation check** (not hypothetical): `geom.BB` is genuinely nonzero both above
      the top active layer and at the bottom active layer's lakebed-interface row: a
      naive uniform `DZ` fill leaked heat through both phantom boundaries; fixed by
      bounding the fill to `KTWB:KB[i]-1`. Post-fix: heat conservation to machine
      precision (`~1e-16` single-step, `~1e-13` over 3000 steps), correct physical
      diffusion behavior (step profile smooths, std `7.6 -> 0.0002`). Full suite:
      498/498 at both `--threads=1`/`--threads=4`. **Not done**: `W` (vertical
      velocity), real `DZ`/`DX` (needs `Turbulence.jl`/Tier-1 `DXI`), ULTIMATE/QUICKEST
      advection, and wiring into `Simulation.jl`'s driver loop (validated standalone
      only so far).
- [ ] `LAM1` derivation traced; `RateMultipliers.jl` implemented for real
- [x] Boundary-condition IO (Tier 1: QIN/TIN/QOT/QDTR/TDTR inflow/outflow/tributary time
      series, `IO/BoundaryReader.jl`) and non-zero-flow forcing (ADMX real; ADMZ/DM still
      need `W`/Tier-1 `AX(JW)`) — see `CLAUDE.md` 2026-08-23/24 entries for the full
      trace/validation/bug-fix history. `Simulation.jl`'s `run_forced_simulation!` now
      runs a real boundary-forced simulation (QIN/QOT/QDTR/TDTR + temperature transport),
      not just the zero-flow sanity check.
- [x] Real adaptive timestep (`Hydrodynamics/AdaptiveTimestep.jl`, full step-detect-
      rollback-retry CFL check + DLTMAX/DLTF schedule) — built and unit-validated
      (532/532 full suite), but NOT yet wired into `run_forced_simulation!`/
      `Simulation.jl` (both still use a fixed `dlt`) — see `CLAUDE.md`.
- [x] `PLACE_QIN` (real density-driven inflow plunge-point placement,
      `Hydrodynamics/FreeSurface.jl`'s `apply_inflow_boundary!`) — both real branches
      ported (density-search plunge + BH1-proportional whole-column spread).
- [x] First Fortran reference-output comparison — DONE 2026-08-24, against real DET
      `outputs/tsr_1_seg33.csv` (a genuine prior Fortran run's own TSR output, not just
      boundary data). Found real `ELWS`/`T2` divergence from the reference growing over
      several days (`ELWS`: `+0.011m` → `-0.86m` by day 4.4; `T2`: exact match at day 1
      → `+2.5°C` by day 4.4, plus a large-but-smooth, non-buggy local swing). `PLACE_QIN`
      was hypothesized and ported as the likely fix but made no difference for DET
      (confirmed via direct trace: real `TIND`≈2.2-2.6°C is actually LESS dense than the
      5.0°C initial condition, freshwater's density-maximum anomaly near 4°C — correct
      physics, not a bug). **Divergence root cause still OPEN** — leading suspect is the
      placeholder constant `DZ` standing in for a real `Turbulence.jl` closure. See
      `CLAUDE.md`'s 2026-08-24 section for the full investigation, including a
      self-caught misdiagnosis (mistook a sampling-interval artifact for an instability
      bug, corrected before acting on it).
- [x] Real TKE turbulence closure (`Hydrodynamics/Turbulence.jl`) — DONE 2026-08-24,
      same session as the comparison above. Confirmed real DET's control file uses
      `AZC='TKE'` (not a simpler algebraic closure) and ported `az.f90`'s
      `CALCULATE_TKE` for real. Found a real, unavoidable dependency before writing any
      Julia: the closure's wind/friction forcing terms need `MET.csv`/`FRIC`, neither
      read by this port — TKE production here comes from velocity shear only (user
      chose "port now, MET later"). Validating against real DET data found a genuine
      regression (`T2` blew up to `>99°C`), traced to TKE correctly decaying to its
      floor and exposing that the explicit advection scheme had no CFL safeguard of its
      own (the old placeholder constant `DZ` had been accidentally providing that
      stability). Wired the previously-built-but-unused adaptive timestep
      (`step_hydrodynamics_adaptive!`) into `Simulation.jl`'s `run_forced_simulation!`
      — didn't fix the blow-up (the CFL check only covers hydrodynamic stability, not
      thermal transport, a distinct still-open gap), but found+fixed a real snapshot
      gap along the way (`TKE`/`AZ`/`DZ`/`AZT` weren't included, risking double-counted
      TKE on a retry). Resolved the blow-up with a flagged, explicitly-non-physical
      `DZ_STABILITY_FLOOR` stopgap. Net result: TKE is real and safely wired, but
      hasn't yet moved the `ELWS`/`T2` divergence from the comparison above — its main
      lever (wind forcing) needs `MET.csv`. See `CLAUDE.md`'s 2026-08-24 section for
      the full investigation chain.
- [ ] `MET.csv` reading (Tier 1) — needed to give the TKE closure real wind forcing,
      the most likely lever to meaningfully close the comparison divergence
- [ ] Real thermal-transport stability criterion for the adaptive timestep — currently
      blind to advection instability (only checks hydrodynamic/momentum CFL)
- [ ] Cross-group kinetics coupling investigation resumed (paused mid-trace — see
      `CLAUDE.md` "Open questions", and the note in `Kinetics.jl`)
- [x] I/O reference mapping against v4.5 Excel doc: `tools/xlsx_to_yaml/convert.jl` reads
      the real `.xlsm` control-file workbook (the source of truth `w2_con.csv` is
      exported from) and emits a commented `w2_config.yaml`, validated against known
      Detroit values — see [Tools](Tools) for scope/limitations. `InputReader.jl` itself
      still reads `w2_con.csv`, not this YAML — retargeting it is separate future work.
- [x] `LongitudinalProfile.jl` plot layout changed to a single-row, whole-grid
      (x = segment index 1:IMX) plot with one shared legend, output now written to
      `DetroitReservoir/Outputs/` instead of the repo root; `test/runtests.jl` updated
      to save there
