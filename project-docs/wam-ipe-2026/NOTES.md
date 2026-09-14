# WAM-IPE 2026

## Project Status — PAUSED 2026-09-04
**Standalone IPE runs end-to-end on Hera** (`ipe-install/bin/ipe.x`, autotools,
spack-stack 1.8.0; Path B, run dir `.../wam-ipe-2026/run-ipe-march2013/`) — with the
empirical Weimer E-field, including a full 24h March-2013 run (exit 0) done overnight.
Reads grid + state, runs MSIS + transport + Weimer, writes output. Paused here — next
session: check the 24h outputs, then Path A (compset harness) for the sustainable
workflow, or move to George's actual dev tasks once scoped.

**Resolved:** the `DYNAMO_EFIELD=T` segfault from the first run was **not a dynamo bug** —
`IPE.inp`'s `TIME_STEP=180D0` (3 min, an experimental leftover value) was too coarse for
the transport CFL condition, tripping the unclamped `IPE_Plasma_Class.F90:906` "convection
too far" path → OOB → SIGSEGV. George confirmed the dynamo solver itself is fine; its
E-field output is physically interchangeable with the empirical (Weimer) one. Ran a full
24h March-2013 case successfully overnight (exit 0) with `DYNAMO_EFIELD=F`.

**New side project — local IPE build:** see `ipe-local` project
(`C:\Users\george.millward\ipe-local\NOTES.md` + `PLAN.md`; working copy
`D:\ipe-local\IPE\`). Deep grid/algorithm analysis on this Windows machine, outside the
Hera/Slurm loop — bypasses ESMF/COMIO (confirmed unconditional `configure` requirement,
not worth standing up) and drives the physics classes directly. Local toolchain
(MSYS2 + gfortran + HDF5 + MS-MPI) verified working as of 2026-09-04.
`flip`/`empirical_efield`/`msise00` are per-flux-tube/per-plane and genuinely
2D-sliceable; `dynamo` is a global (all-mp) 2D elliptic solve and can't be sliced, but is
cheap to run standalone-global on a PC.

### First-run gotchas (Path B)
- **`IPE_FIX_STANDALONE.tar.gz` is a bad bundle** — its `IPE_State.apex.201303160000.h5`
  extracts as a **1.8 KB stub**. Use the real 3.27 GB file straight from
  `WAM-IPE_DATA/IPE_FIX/IPE_State.apex.201303160000.h5` (all state files 2013→2024 are
  3275436344 B — the format is stable, so vintage doesn't matter for reading). The
  bundle's `IPE_Grid.h5` was fine (3.4 GB).
- **Weimer 2005 (`POTENTIAL_MODEL=2`) needs extra coeffs** not in the bundle:
  `global_idea_coeff_W05{scEpot,scBpot,scBndy}.dat` + `W05SCHAtable.dat` from
  `WAM-IPE_DATA/WAM_FIX/WAM_gh_l150/`.
- Grid: **NMP=80, NLP=170, nFluxTube=1115** → 40 MPI ranks (2 planes/rank, 1 Hera node).
- `IPE.inp` for standalone: `READ_APEX_NEUTRALS=F`, `DYNAMO_EFIELD=F` (for now); keep
  Violet's `&FORCING` block verbatim (`F107_KP_SKIP_SIZE=2160` lines up with her
  `wam_input_f107_kp.txt` for a 201303160000 start).
- `IPE/scripts/post.py` turns a state file into plottable output.
- Working run dir contents: `IPE_Grid.h5`, `IPE_State.apex.201303160000.h5`,
  `wam_input_f107_kp.txt`, `IPE.inp`, `run.slurm`, coeff `.dat`s (MSIS/HWM/DWM +
  `wei96.cofcnts`, `global_idea_*`), + the 4 W05 files.

## What This Is
WAM-IPE = NOAA's coupled whole-atmosphere / ionosphere-plasmasphere model for
upper-atmosphere & ionosphere space-weather forecasting.
- **WAM** — global spectral model (GSM/GFS lineage) extended to ~600 km; supplies neutral
  winds/temp/composition + tides/planetary waves.
- **IPE** — first-principles ionosphere+plasmasphere on a geomagnetic **Apex** grid;
  ion/electron densities, temperatures, velocities along field lines + electrodynamic
  potential.
- **Coupling** — two-way via NUOPC/ESMF ("NEMS" app infrastructure).

## User Background — leverage this
George has worked across the WAM-IPE lineage for years, especially **IPE**:
IGRF-based **Apex magnetic field** + grid generation, and the **electrodynamics**
(dynamo / potential solver, low-lat drivers). Assume deep domain knowledge — don't
over-explain ionospheric physics, Apex coords, or IPE numerics. DO help with: NEMS/NUOPC
build & run machinery, HERA specifics, workflow/automation, code modernization,
diagnostics, and the WAM side.

**Predecessor: Zhuxiao Li** — George is taking this over directly from her. She is the
primary reference for how everything is run, and owns/maintains `WAM-IPE_DATA/` on Hera.

## Working arrangement
No direct HERA access from the workstation. George runs all commands on HERA; notes are kept
in `PLAN.md` / this file / `BUILD_HERA_IPE.md`. Local workstation: Windows 11,
git 2.53.0, no `gh`. Project docs live at `C:\Users\george.millward\wam-ipe-2026`.
Hera access = SSH with **Yubikey MFA** (PIN + touch; RSA disabled).

### File transfer Hera ⇄ Windows — use **Globus**, not scp/sftp
`scp`/`sftp` from Windows fail here: the Gov banner + MFA break the legacy protocol
("Received message too long"), and native Windows OpenSSH can't do `ControlMaster`
("getsockname failed: Not a socket"). Working method:
- app.globus.org → File Manager.
- **Hera side:** collection **`noaardhpcs#ursa`** — NOT a "hera" collection; `/scratch3`
  and `/scratch4` are Ursa-owned filesystems cross-mounted on Hera (same files, same
  paths). First use → Yubikey auth, lasts days.
- **Laptop side:** Globus Connect Personal (tray app; Options → Access → add
  `D:\wam-ipe-2026` Writable → appears as `/D/wam-ipe-2026/`).
- Select files → Start. Background, emails on completion. Right tool for multi-GB HDF5.
- If a trusted-host transfer is refused: stage into `/scratch3/data_untrusted/...` and
  use `noaardhpcs#ursa_untrusted`.

---

## Repository
- **GitHub:** https://github.com/NOAA-SWPC/GSMWAM-IPE ("Coupled NEMS application for space
  weather modeling"). NEMS-generation build (`gmake app=`), **not** the newer UFS CMake.
- **Branch: `develop`** (chosen over `master`/v1.0 — see below). Direct commit rights;
  George works in a personal feature branch off `develop`.
- **Wiki:** thin — a Quick-Start (clone + `gmake` build only) + one SWIO note.
  IPE submodule wiki: https://github.com/NOAA-SWPC/IPE/wiki/IPE-Quick-Start-Guide
- **Submodules** (`develop`): `NEMS`, `WAM`, `IPE`, `SWIO`, `DATAPOLL` (all
  `github.com/NOAA-SWPC/`). Land in detached HEAD — `git checkout <branch>` before
  committing in one.

### Why `develop`, not `master`
`master`/v1.0's Hera modulefile is a ~2019-era Tcl NEMS file loading modules retired on
Hera (`intel/18.0.5`, `impi/2018`, old NCEPLIBS, `esmf/8.0.0`, comio from
Raffaele Montuoro's area). `develop` already carries the modernized **spack-stack Lua**
modulefile + ~345 commits of fixes. Caveat: if a handover reference run was generated
from a `master` tag, check that tag out transiently just for the bit-comparison.

### Repo layout (top level)
- `*.appBuilder` — `coupledWAM_IPE`, `coupledWAM_IPE_SWIO`, `coupledWAM_IPE_SWIO_DATAPOLL`,
  `standaloneWAM`, `standaloneIPE` (the last = `COMPONENTS=( IPE )`)
- `NEMS/` — build driver: `cd NEMS && gmake -j app=<APP> build`
- `WAM/ IPE/ SWIO/ DATAPOLL/` — model components
- `conf/` — `configure.<target>.<platform>.<compiler>` (Hera, Jet, Gaea, Derecho, WCOSS…)
- `modulefiles/hera.intel/wam-ipe.lua` — spack-stack env (see below)
- `compsets/` — per-machine `*.input` fragments
- `scripts/compsets/` — **run harness**: `user.config`, `submit.sh`, case `.config`s,
  `config/` (workflow.sh), `exglobal/`, `parm/`
- `scripts/plot/`, `scripts/interpolate_input_parameters/`, `scripts/parse_f107_xml`
- `parm/` — namelist templates
- `tests/`, `doc/` — mostly inherited NEMSfv3gfs cruft (`doc/README_HERA.txt` NOT
  authoritative)

### The IPE submodule — https://github.com/NOAA-SWPC/IPE (GPL-3.0)
Pure model code + GNU Autotools. No run configs / test data in the repo.
`src/`: `IPE_Driver.F90`, `IPE_Wrapper.F90`, `ipeCap.F90`, `ipeMethods.F90`,
`ipelib/{dynamo,empirical_efield,flip,msise00,shared}/`
(`dynamo`=electrodynamics, `flip`=field-line ionosphere physics, `empirical_efield`=
Weimer/empirical E-field, `msise00`=neutral atmosphere). `scripts/` = post-processing
(`post.py`). `configure.ac` switches: `--enable-coupling` (default yes → use
`--disable-coupling`), `--enable-safe-fp`, `--enable-debug`. No `--with-hdf5` (env-based).

---

## HERA checkout
- **Path:** `/scratch3/NCEPDEV/swpc/George.Millward/wam-ipe-2026/GSMWAM-IPE`
- **Project/allocation:** `swpc` (find via `saccount_params`). Login node e.g. `hfe02`.
- Cloned `master` then `git checkout develop && git submodule sync --recursive &&
  git submodule update --init --recursive`.
- Autotools build tree: `.../wam-ipe-2026/build-ipe/`, install: `.../wam-ipe-2026/ipe-install/`

## Build environment — `modulefiles/hera.intel/wam-ipe.lua` (VERIFIED working 2026-09-02)
```
cd GSMWAM-IPE && module purge && module use modulefiles && module load hera.intel/wam-ipe
```
Loads **spack-stack 1.8.0** (`ue-intel-2021.5.0`): stack-intel/2021.5.0,
stack-intel-oneapi-mpi/2021.5.1, hdf5/1.14.3, netcdf-c/4.9.2, netcdf-fortran/4.6.1,
esmf/8.6.1, nemsio/2.5.4, sp/2.5.0, parallel-netcdf/1.12.3, parallelio/2.6.2,
comio/0.0.11_hera, anaconda3-2024.02. Also pulls intel/2022.1.2 + impi/2022.1.2.
Sets `FC=mpiifort CC=mpiicc CXX=mpiicpc`, `I_MPI_ADJUST_ALLTOALLV=0`.
comio comes from `HOMEwfs/modulefiles` else `Adam.Kubaryk/modulefiles` /
`WAM-IPE_hera_util/modulefiles`.

---

## Building standalone IPE — two paths

### Path A — NEMS AppBuilder (matches the group / Zhuxiao / ops) — PRIMARY
```
cd GSMWAM-IPE/NEMS && gmake -j app=standaloneIPE build
```
Produces a NEMS-linked exe (likely `NEMS.x`, IPE component only). Drives via the
`scripts/compsets/` harness → automated run-dir setup. Clean:
`gmake app=standaloneIPE clean|distclean`. Debug: add `IPE_MAKEOPT=DEBUG=Y` to the
`.appBuilder`.

### Path B — IPE autotools (DONE 2026-09-02) — fast dev loop for pure IPE edits
VPATH build in `.../wam-ipe-2026/build-ipe/`:
```
../GSMWAM-IPE/IPE/configure --disable-coupling --prefix=$PWD/../ipe-install
make -j 4 && make install     # -> ../ipe-install/bin/ipe.x  (~5.8 MB)
```
`configure` is committed (no `autoreconf` needed). Even with `--disable-coupling` the
standalone driver links **ESMF + COMIO**, so the full `wam-ipe` module load is required.
Full recipe in `BUILD_HERA_IPE.md`.

---

## Running standalone IPE — the compset harness

`scripts/compsets/user.config` is the single driver; `./submit.sh` reads it, builds the
run dir on stmp, instantiates `IPE.inp` from templates, writes + submits the Slurm job.

Key `user.config` settings for standalone IPE (from Zhuxiao's, adapted):
```
export MODE="standaloneIPE"      # valid: WAM-IPE | standaloneWAM | standaloneIPE | standaloneGSM
export SWIO=".false."            # (Zhuxiao's coupled default was .true.)
export ACCOUNT=swpc
export QUEUE=debug
export JOBNAME=ipe_march2013
export CDATE=2013031600          # March 2013 storm init
export IC_DIR=/scratch3/NCEPDEV/swpc/WAM-IPE_DATA/ICS/$MODE/$CDATE   # standaloneIPE symlinks to ICS/WAM-IPE/<CDATE>
export IPE_IC_DIR=/scratch3/NCEPDEV/swpc/WAM-IPE_DATA/IPE_FIX
export FHMAX=1                   # forecast segment length (hours) — keep short for first test
export IPEFREQ=3600             # seconds between IPE output
export DELTIM_IPE=300           # IPE timestep
export NPROCIPE=40              # ← IPE MPI task count
export DYNAMO_EFIELD="T"
export INPUT_PARAMETERS=realtime # uses wam_input_f107_kp.txt from IC_DIR
```
Then: `cd scripts/compsets && ./submit.sh`. Run dir appears under
`/scratch3/NCEPDEV/stmp/George.Millward/...`.

IPE decomposes over **NMP** (magnetic-longitude planes); each rank owns `mp_low:mp_high`
(`IPE_Plasma_Class.F90`). `NPROCIPE=40` works; task count divides NMP (standard grid
NMP≈80, NLP≈170 — verify with `h5dump -H` on `IPE_Grid.h5`).

### IPE.inp reference (namelist reader: `IPE/src/ipelib/IPE_Model_Parameters_Class.F90` L169–180)
Groups/keys: `SpaceManagement`(grid_file); `TimeStepping`(time_step, start_time, end_time,
msis_time_step, initial_timestamp); `Forcing`(solar_forcing_time_step, f107_kp_size,
f107_kp_interval, f107_kp_skip_size, f107_kp_data_size, f107_kp_read_in_start,
f107_kp_file, f107_kp_realtime_interval); `FileIO`(read_apex_neutrals,
read_geographic_neutrals, write_apex_neutrals, write_geographic_neutrals,
file_output_frequency, file_prefix, file_extension); `IPECAP`(mesh_height_min/max,
mesh_fill, mesh_write, mesh_write_file); `ElDyn`(dynamo_efield);
`OPERATIONAL`(colfac, offset1_deg, offset2_deg, potential_model, hpeq,
transport_highlat_lp, perp_transport_max_lp, vertical_wind_limit).
- Rank-0 reads then MPI-broadcasts (ibuf, L318/370). Default `read_apex_neutrals=.TRUE.`
- **Standalone ⇒ `read_apex_neutrals=F`** — confirmed: `IPE_Neutrals_Class.F90:220` uses
  MSIS exactly when `.NOT. read_apex_neutrals` (no WAM to supply neutrals).
- Initial plasma state = `IPE_State.apex.<initial_timestamp>.h5` by filename convention
  in the run dir (not a namelist path).

A fully-filled example (Violet Player's `coupled_march_2013/IPE.inp`, 48 h):
```
&SPACEMANAGEMENT  GRID_FILE = 'IPE_Grid.h5', /
&TIMESTEPPING  TIME_STEP=180D0, START_TIME=0.0D0, END_TIME=172800.0D0,
  MSIS_TIME_STEP=900.D0, INITIAL_TIMESTAMP=201303160000 /
&FORCING  SOLAR_FORCING_TIME_STEP=60.0D0, F107_KP_SIZE=5041, F107_KP_INTERVAL=60,
  F107_KP_SKIP_SIZE=2160, F107_KP_DATA_SIZE=5041, F107_KP_READ_IN_START=0,
  F107_KP_FILE='./wam_input_f107_kp.txt', F107_KP_REALTIME_INTERVAL= /
&FILEIO  READ_APEX_NEUTRALS=T,   ! <- set F for standalone
  WRITE_APEX_NEUTRALS=T, WRITE_GEOGRAPHIC_NEUTRALS=T, FILE_OUTPUT_FREQUENCY=1800.0D0
  FILE_PREFIX=IPE_State.apex., FILE_EXTENSION=.h5 /
&ipecap  mesh_height_min=0. mesh_height_max=2000. mesh_write=0 mesh_write_file='ipemesh' mesh_fill=1 /
&ELDYN  DYNAMO_EFIELD=T /
&OPERATIONAL  COLFAC=1.3 OFFSET1_DEG=5.0 OFFSET2_DEG=20.0 POTENTIAL_MODEL=2 HPEQ=0.0
  TRANSPORT_HIGHLAT_LP=30 PERP_TRANSPORT_MAX_LP=151 VERTICAL_WIND_LIMIT=100.0 /
```

---

## Hera data & run-dir locations (SWPC scratch)

### `/scratch3/NCEPDEV/swpc/WAM-IPE_DATA/` — input data repository (owned by Zhuxiao Li)
- `IPE_FIX/IPE_FIX_STANDALONE.tar.gz` (1.2 GB) — **ready-made standalone March-2013
  bundle**: `IPE_Grid.h5`, `IPE_State.apex.201303160000.h5`, `tiros_spectra`,
  `wei96.cofcnts`, `ionprof`, `dwm07b104i.dat`, `gd2qd.dat`,
  `global_idea_coeff_{h,l}flux.dat`, `global_idea_wei96.cofcnts`, `hwm123114.bin`
- `IPE_FIX/IPE_Grid.h5` (3.5 GB, 2019, also `.nc`) — standard-res Apex grid
- `IPE_FIX/IPE_State.apex.<YYYYMMDDHHMM>.h5` (3.3 GB) — plasma ICs; real anchor dates
  incl. **201303160000**, 200311110000, 201301010000, 202012170000, 202112170000,
  202208080000, 202301270000, …
- `IPE_FIX_HIRES/` — high-res grid variant
- `ICS/standaloneIPE -> WAM-IPE`; `ICS/WAM-IPE/<CDATE>/` — ~185 per-date IC sets
- `INPUT_PARAMETERS/{KP_AP_F107,F107,KP_AP,EUV,OMNI,24HR_KP_AVG,AURORA_POWER,OVATION}`
- `EUV/`, `WAM_FIX/`, `dcom/` (realtime)
- Newer partial snapshot: `.../WAM-IPE_DATA_20251023/`
- `wam_input_f107_kp.txt` (F10.7/Kp forcing) — in existing run dirs, or generate via
  `wam-ipe_workflow/ush/sw_from_f107_kp.py`

### Zhuxiao Li — `/scratch3/NCEPDEV/swpc/Zhuxiao.Li/`
- `save_git/git/` — ~60 GSMWAM-IPE checkouts, one per experiment
  (`GSMWAM-IPE_develop_tip_20250815`, `_ops`, `_scratch34_coupled`,
  `_driver_parser_updates`, `_ipe_fix_new2`, `_Highres`, `_Astrid_IPEgrid`, …)
- `fixed_height_outputs/` — IPE grid-height work
- `exec/` — small NCEP utils (ndate, sighdr…)
- Runs land on `/scratch3/NCEPDEV/stmp/Zhuxiao.Li/{stmp2,stmp4}`

### Other references (standard IPE only)
- `Tzu-Wei.Fang/save/IPE/trunk_electrodynamics_44514_clean/run/` — clean trunk-IPE
  standalone baseline (old SVN-era; `_readwam`, `_PPEF`, `_feedback` variants)
- `Tzu-Wei.Fang/save/IPE/ipe_TGCM_Jan2013/` — IPE forced by TIEGCM neutrals
- `Violet.Player/stmp4_bkp/coupled_march_2013/` — full March 2013 run dir, standard grid,
  namelist matched our reader (coupled, but IPE side reusable); also `.../nctest/`
- `Adam.Kubaryk/hera/wam-ipe_workflow/` — the NCO/ecFlow ops workflow (coupled/realtime;
  IPE.inp template at `parm/parm_wamipe/IPE.inp`; no standalone launcher)
- `WAM-IPE_hera_util/util/sorc/{ipeplot,ipe_conv}` — IPE plotting + output conversion
- `Astrid.Maute/simulations/stmp2/Astrid.Maute/standaloneIPE*` etc. — ⚠ **high-res /
  new-grid IPE development**, non-standard dims/files. Reference for grid work later,
  NOT for a first standard run.

### People
- **Zhuxiao Li** — predecessor, primary reference, owns WAM-IPE_DATA
- Adam Kubaryk — workflow/ops maintainer
- Tzu-Wei Fang, Violet Player — ran standard standalone IPE
- Astrid Maute — high-res grid development
- Raffaele Montuoro — historical WAM-IPE lead (predecessor to all)

---

## Notes / future tasks
- **IPE grid rework** (future): `IPE_Grid.h5` is 2019-vintage and IPE-specific. Related in
  lineage to but distinct from George's **GIP grid** (`generate_grid` project — IGRF-13 +
  along-tube height-formula redesign). Deferred until after first runs.
- **GT-GIP** (aka GT_GIP): small standalone global-ionosphere code, runs on a PC/Mac.
  WAM-IPE is large, HERA/WCOSS only. Separate efforts; findings cross-transfer.
- Standard benchmark = **March 2013** storm (17 Mar 2013). Ops config name = "IPE05".
- George runs/develops "in various ways" — expect parallel threads (ops-style runs,
  science experiments, code changes). Track them in `PLAN.md` §5.
- Prefer inspecting the real repo/scratch over recalling WAM-IPE details from memory —
  the code has drifted across NEMS generations.
