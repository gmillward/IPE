# IPE Local (Windows) — grid & algorithm analysis sandbox

## Purpose
Side project alongside [[wam-ipe-2026]]: run **IPE's physics code directly on this
Windows machine** (no Hera/Slurm round-trip) for deep analysis of the grid and
algorithms — starting with a genuine 2D slice (one flux tube / one magnetic-longitude
plane): FLIP transport, MSIS/HWM neutrals, empirical (Weimer) E-field. The global
self-consistent dynamo is a separate, already-2D (colat×mlt) problem that can be run
standalone-global later, not sliced.

Not a reproduction of the full coupled model — deliberately bypasses the ESMF/NUOPC/
COMIO coupling shell entirely and drives the physics classes as a library from a custom
driver. This is a sandbox for understanding/modifying the code, not for forecasts.

## Locations
- **Docs (this folder):** `C:\Users\george.millward\ipe-local\`
- **Working copy / build:** `D:\ipe-local\IPE\` — full clone of
  `https://github.com/NOAA-SWPC/IPE.git`, branch `develop` (matches Hera). Confirmed
  identical to George's earlier `D:\wam-ipe-2026\IPE_src\` copy (diffs were only line
  endings from the Globus transfer, no real content differences).
- GitHub: forked `NOAA-SWPC/IPE` → `gmillward/IPE` (public) ✅. Remote `mine` added on
  `D:\ipe-local\IPE` (`origin` = upstream NOAA-SWPC, `mine` = the fork); push verified
  working (`git push mine develop` → already in sync since fork time).

## Why not the real `configure`/`make`
`configure.ac` **unconditionally requires COMIO and ESMF** — `--disable-coupling` does
NOT skip them (`AX_LIB_COMIO` / `AX_LIB_ESMF` checks, `AC_MSG_ERROR` if missing). COMIO
is SWPC-internal with no public source; ESMF is a large build. Neither is worth standing
up on Windows just for algorithm analysis. **Confirmed with George: not needed for this.**

**Approach instead:** compile the physics classes directly with a hand-written Makefile,
bypassing `ipeCap.F90` / `IPE_Wrapper.F90` / `IPE_Driver.F90` (the ESMF coupling layer)
and writing our own small driver `program`.

### MPI is still needed, but trivially
`IPE_Plasma_Class.F90` retains a handful of MPI calls even at 1 rank (`MPI_Init`,
`MPI_Comm_rank/size`, `MPI_Allreduce`, `MPI_Waitall`) — it special-cases
`mpi_layer % n_ranks == 1` to skip the actual halo-exchange send/recv, but MPI still
needs to be initialized. Real MS-MPI (not a stub) was installed so multi-rank experiments
(e.g. the global dynamo across several longitude planes) stay possible later.

## Local build environment — VERIFIED WORKING (2026-09-04)
- **MSYS2** at `C:\msys64` (installed via the official installer, silent:
  `msys2-x86_64-latest.exe install --root C:\msys64 --confirm-command`).
- Packages (mingw64 subsystem): `mingw-w64-x86_64-gcc-fortran` (gfortran 16.2.0),
  `mingw-w64-x86_64-hdf5` (incl. Fortran bindings — `h5fc`, `hdf5.mod`),
  `mingw-w64-x86_64-make`, `autoconf`, `automake`, `libtool`, `mingw-w64-x86_64-msmpi`.
- **MS-MPI runtime** installed separately from
  `https://github.com/microsoft/Microsoft-MPI/releases/download/v10.1.1/msmpisetup.exe`
  (silent: `-unattend -force`) — version matched to MSYS2's `msmpi` package (10.1.1).
  Installs to `C:\Program Files\Microsoft MPI\Bin\mpiexec.exe` +
  `C:\Windows\System32\msmpi.dll`.
- **Gotcha:** Git Bash's own `/mingw64` (from `C:\Program Files\Git\mingw64`) shadows
  MSYS2's `/mingw64` (`C:\msys64\mingw64`) when running from the Bash tool — **always use
  full paths**: `/c/msys64/mingw64/bin/gfortran.exe`,
  `-I/c/msys64/mingw64/include -L/c/msys64/mingw64/lib`, and
  `"/c/Program Files/Microsoft MPI/Bin/mpiexec.exe"`.
- **Smoke test passed:** `D:\ipe-local\mpi_smoketest.f90` — trivial `MPI_Allreduce`,
  compiled with MSYS2 gfortran + `-lmsmpi`, ran correctly via `mpiexec -n 1` and `-n 4`.

### Working compile/run recipe
```bash
GF=/c/msys64/mingw64/bin/gfortran.exe
"$GF" -I/c/msys64/mingw64/include yourprog.f90 -o yourprog.exe \
      -L/c/msys64/mingw64/lib -lmsmpi
"/c/Program Files/Microsoft MPI/Bin/mpiexec.exe" -n <N> ./yourprog.exe
```
Add `-I/c/msys64/mingw64/include $(h5fc -show | grep -o '\-lhdf5.*')`-style flags once
HDF5 I/O is needed (or just call `/c/msys64/mingw64/bin/h5fc` directly as the Fortran
front-end instead of raw gfortran, which already bakes in the HDF5 flags).

## Physics library MPI/ESMF audit
Confirmed MPI/ESMF-free: `ipelib/{flip, empirical_efield, msise00, shared}` (only their
`Makefile.in` mentions MPI — build flags, not code).
Uses MPI: `IPE_Wrapper.F90`, `ipeCap.F90`, `ipeMethods.F90`, `IPE_MPI_Layer_Class.F90`,
`IPE_Model_Class.F90`, `IPE_Model_Parameters_Class.F90` (namelist broadcast),
`IPE_Plasma_Class.F90` (halo exchange, skippable at n_ranks==1 as above).

## Project status: PAUSED 2026-09-04 — resume with Phase 2 (see PLAN.md)
Toolchain proven, source forked + remote wired up. Nothing built from the physics
classes yet — that's the very next thing to do when picked back up.

## Next steps
1. ~~Fork confirmation from George~~ ✅ done — remote `mine` verified.
2. Start compiling the physics-class dependency chain with the local toolchain — likely
   order: `IPE_Precision.F90` → `IPE_Constants_Dictionary.F90` →
   `IPE_Common_Routines.F90` → `shared/` → `IPE_Grid_Class.F90` → `flip`/
   `empirical_efield`/`msise00` → `IPE_Neutrals_Class.F90` →
   `IPE_Forcing_Class.F90` → `IPE_MPI_Layer_Class.F90` → `IPE_Plasma_Class.F90` →
   `IPE_Electrodynamics_Class.F90`. Expect missing-dependency iteration.
2b. Check `IPE_Model_Parameters_Class.F90` for any COMIO/ESMF leakage beyond the
    top-level driver — may need a namelist-only reader without the MPI broadcast, or
    just run it at n_ranks==1 where broadcast is a no-op-ish single-process call.
3. Write the custom driver: read `IPE_Grid.h5` (single mp plane or full grid, rank
   decides), read an `IPE_State.apex.*.h5` IC (already have real ones from Hera runs —
   `D:\wam-ipe-2026\IPE_Grid.h5`, `IPE_State.apex.201303170000.h5`), step FLIP + MSIS +
   empirical E-field for N timesteps, dump arrays (HDF5 or simple binary/npy) for Python
   analysis.
4. Python side: `h5py`/`numpy`/`matplotlib` already available (Python 3.11 native on
   this machine) for grid/output visualization.

## Cross-reference
See `wam-ipe-2026` project (`C:\Users\george.millward\wam-ipe-2026\NOTES.md`) for the
Hera side: same codebase, same grid, running via Slurm/spack-stack. This local sandbox
uses the real `IPE_Grid.h5` and state files already pulled from Hera via Globus.

## Data files — locations
- **This Windows machine:** `D:\wam-ipe-2026\` (`IPE_Grid.h5`, `IPE_State.apex.201303170000.h5`,
  `IPE.inp`, `wam_input_f107_kp.txt`, coeff `.dat`s, run log) — pulled from Hera via Globus.
- **Linux box `bes-r2o-lx`:** `/data2/george.millward/wam-ipe-2026/` — copy of the same 18
  data files (6.4 GB), rsync'd 2026-09-24, sizes verified. (`IPE_src\` partial source not
  copied — superseded by the full clone.) SSH to `bes-r2o-lx` works with key auth **from
  WSL only** (Windows OpenSSH has no key there and falls back to a password prompt);
  WSL can be driven via script files run as `wsl -d Ubuntu -- bash /mnt/c/.../x.sh`
  (inline quoting through PowerShell gets mangled — use a script file).
- **Hera (original):** `/scratch3/NCEPDEV/swpc/George.Millward/wam-ipe-2026/run-ipe-march2013/`.

## Docs backed up across machines
Both this project's docs and `wam-ipe-2026`'s are mirrored to the **`docs` branch** of
`gmillward/IPE` (the fork, `D:\ipe-local\IPE`, remote `mine`) under `project-docs/`
(`project-docs/ipe-local/`, `project-docs/wam-ipe-2026/`) — pushed 2026-09-14. Never
merged into `develop`, never pushed to `origin` (upstream NOAA-SWPC). To pick up on
another machine: `git clone -b docs https://github.com/gmillward/IPE.git` (or
`git fetch`+`checkout docs` in an existing clone) and copy `project-docs/*` back out to
the usual `NOTES.md`/`PLAN.md` locations — this branch is a snapshot, not synced live.
