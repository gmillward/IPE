# IPE Local — Plan

_Last updated: 2026-09-04_

## 1. Purpose
Build and run IPE's physics code (grid, FLIP transport, electrodynamics, neutral
atmosphere) directly on George's Windows machine, decoupled from Hera/Slurm, for fast
iterative analysis of the grid and algorithms. Companion to `wam-ipe-2026`.

## 2. Phases

### Phase 0 — Toolchain ✅ (2026-09-04)
- [x] WSL2: on 2026-09-04 it failed to start from a non-interactive tool context (Windows logon-type
      error 0x80070569), so the MSYS2 route was taken. **Update 2026-09-24: WSL (Ubuntu) now
      launches fine from scripted tools and George uses it interactively** (it has the SSH
      key for `bes-r2o-lx`). It remains an option for the local build if wanted — not yet
      checked whether its Ubuntu has gfortran/HDF5.
- [x] MSYS2 installed (`C:\msys64`): gfortran 16.2.0, HDF5+Fortran, make, autotools.
- [x] MS-MPI runtime installed (v10.1.1, matched to MSYS2's `msmpi` package).
- [x] Smoke test: MPI Fortran program compiles + runs correctly at `-n 1` and `-n 4`.

### Phase 1 — Source ✅
- [x] Cloned `NOAA-SWPC/IPE` (`develop`) to `D:\ipe-local\IPE` — matches Hera, matches
      George's earlier partial copy (line-ending diffs only).
- [x] Forked to `gmillward/IPE` (public) on GitHub. Remote `mine` added on
      `D:\ipe-local\IPE`; `git push mine develop` verified working.

### Phase 2 — Compile the physics chain  ← NEXT
Bypass `configure`/ESMF/COMIO entirely (confirmed unconditional hard requirement of the
real build — not worth standing up for this). Hand-written Makefile, direct gfortran/h5fc
compiles. Work through the dependency chain bottom-up:
`IPE_Precision` → `IPE_Constants_Dictionary` → `IPE_Common_Routines` → `ipelib/shared` →
`IPE_Grid_Class` → `flip` / `empirical_efield` / `msise00` → `IPE_Neutrals_Class` →
`IPE_Forcing_Class` → `IPE_MPI_Layer_Class` → `IPE_Plasma_Class` →
`IPE_Electrodynamics_Class`.
- [ ] Get each module compiling in order, fixing missing deps/includes as they surface.
- [ ] Confirm `IPE_Model_Parameters_Class.F90` (namelist read + MPI broadcast) works
      cleanly at 1 rank.

### Phase 3 — Custom driver (2D slice)
- [ ] Write a small `program` that: reads `IPE_Grid.h5` (already have a copy locally at
      `D:\wam-ipe-2026\IPE_Grid.h5`), reads an IC (`IPE_State.apex.201303170000.h5` —
      output from the successful Hera run), initializes Grid/Plasma/Forcing/Neutrals
      objects directly (no ipeCap/ESMF), steps FLIP + MSIS + empirical E-field for N
      timesteps at one flux tube / one mp plane, dumps intermediate arrays.
- [ ] Decide slice scope with George: single flux tube first, or single full mp-plane
      (all NLP shells at one longitude)?

### Phase 4 — Analysis tooling
- [ ] Python (h5py/numpy/matplotlib, already on this machine) for reading driver output
      and plotting — height/latitude profiles, grid diagnostics, algorithm comparisons.
- [ ] Later: standalone-global dynamo run (its own 2D colat×mlt solve, not sliced) once
      the FLIP/neutrals/empirical-field chain is solid.

## 3. Decisions Log
- 2026-09-04 — New side project, separate from the Hera/wam-ipe-2026 work but using the
  same codebase and real grid/state files pulled via Globus.
- 2026-09-04 — Skip ESMF/COMIO entirely; drive physics classes directly. Confirmed with
  George — the coupling shell isn't needed for algorithm analysis.
- 2026-09-04 — Real MS-MPI installed (not a stub) to keep multi-rank/global-dynamo
  experiments possible later, even though the initial slice work only needs `-n 1`.
- 2026-09-04 — GitHub: fork `NOAA-SWPC/IPE` to `gmillward/IPE`, public — proper history,
  standard way to keep a personal copy of open-source code.

## 4. Status: PAUSED (2026-09-04)
Phases 0 + 1 complete (toolchain proven, source forked + remote verified). Nothing from
Phase 2 started yet — paused before any physics-class compiling began.

## 5. Next Action (on resume)
Start Phase 2: compile `IPE_Precision.F90` through the shared/grid modules with the
local toolchain (`/c/msys64/mingw64/bin/gfortran.exe` / `h5fc`, full paths — see the
Gotcha in NOTES.md) and see where the dependency chain first breaks. Then decide slice
scope with George (single flux tube vs. single mp-plane) before writing the driver.
