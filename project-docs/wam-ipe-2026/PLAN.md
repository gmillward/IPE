# WAM-IPE 2026 — Project Plan

_Last updated: 2026-09-04_

## 0. Status snapshot — PAUSED 2026-09-04
**Standalone IPE runs end-to-end on Hera** (Path B) with the empirical Weimer E-field,
including a full **24h March-2013 run completed successfully overnight (exit 0)**.
`ipe.x` reads grid + state, runs MSIS + transport + Weimer potential, writes output.

Issues found & resolved along the way:
1. `IPE_FIX_STANDALONE.tar.gz` shipped a **truncated (1.8 KB) `IPE_State.apex.*.h5`** —
   fixed by copying the real 3.27 GB file from `WAM-IPE_DATA/IPE_FIX/`.
2. The first run's segfault under `DYNAMO_EFIELD=T` was **not a dynamo bug** —
   `IPE.inp`'s `TIME_STEP=180D0` (3 min, an experimental leftover value) was too coarse
   for the transport CFL, tripping the unclamped `IPE_Plasma_Class.F90:906` "convection
   too far" path → SIGSEGV. George confirmed the dynamo solver itself is fine (its
   E-field is physically interchangeable with the empirical/Weimer one).
3. File transfer Hera⇄Windows: scp/sftp broke (Gov banner + Yubikey MFA); solved with
   **Globus** (`noaardhpcs#ursa` collection — `/scratch3`,`/scratch4` are Ursa
   filesystems cross-mounted on Hera).

See §3 Phase 3 for the full run log.

**Side project spun off:** running IPE's physics code locally on Windows for
grid/algorithm analysis — see `ipe-local` project
(`C:\Users\george.millward\ipe-local\NOTES.md`/`PLAN.md`). Also paused 2026-09-04,
toolchain proven + source forked, Phase 2 (compiling the physics chain) not yet started.

**Resume points for this project:** (a) try a longer/different-date standalone run if
wanted, (b) Path A (compset harness) for the sustainable workflow, (c) start on George's
actual development tasks once scoped (§4).

## 1. Purpose
Run and develop WAM-IPE on HERA. George is taking the code over from **Zhuxiao Li** and
has long-standing expertise in the **IPE** side — Apex/IGRF magnetic field,
electrodynamics. Initial focus: **standalone IPE**.

## 2. Objectives
- [ ] Stand up a working **standalone IPE** build + run on HERA.
- [ ] Reproduce a known-good IPE reference run (regression baseline).
- [ ] Establish a development workflow: feature branch off `develop`, build, quick test.
- [ ] Identify and scope George's development tasks (§4).
- [ ] Diagnostics / plotting for IPE output (Python; `IPE/scripts/post.py`).
- [ ] _Later:_ coupled WAM-IPE and the WAM side.

## 3. Phases

### Phase 0 — Orientation ✅
Repo identified (`NOAA-SWPC/GSMWAM-IPE`), layout + IPE submodule mapped in `NOTES.md`.
Decided: branch `develop`, direct commits then personal feature branch, standalone IPE
first.

### Phase 1 — HERA prep + clone ✅
- Project code **swpc**; checkout at
  `/scratch3/NCEPDEV/swpc/George.Millward/wam-ipe-2026/GSMWAM-IPE`.
- Cloned, switched to `develop`, submodules init'd (adds `DATAPOLL`).
- [ ] Verify push rights (`git push --dry-run`) before first real commit.

### Phase 2 — Build standalone IPE ✅  (recipe: `BUILD_HERA_IPE.md`)
Autotools (Path B) done: `ipe-install/bin/ipe.x` built with the `hera.intel/wam-ipe`
spack-stack module, `IPE/configure --disable-coupling`, VPATH build in `build-ipe/`.

### Phase 3 — First standalone IPE run  ← IN PROGRESS
Went with **Path B** (hand-rolled) for the first run since `IPE_FIX_STANDALONE.tar.gz`
is self-contained. Run dir:
`/scratch3/NCEPDEV/swpc/George.Millward/wam-ipe-2026/run-ipe-march2013/`

**Run log:**
- [x] Assembled run dir: extracted `IPE_FIX_STANDALONE.tar.gz` (grid + IC + coeffs),
      copied Violet's `wam_input_f107_kp.txt`, wrote `IPE.inp` (Violet's, with
      `READ_APEX_NEUTRALS=F`, `END_TIME=3600`), `run.slurm` (`srun -n 40 ipe.x`,
      `-A swpc -q debug -N 1`). Grid confirmed NMP=80/NLP=170/nFluxTube=1115 → 40 ranks OK.
- [x] Run 1 → died: missing `global_idea_coeff_W05scEpot.dat` (Weimer-2005 potential;
      `POTENTIAL_MODEL=2`). **Fix:** the standalone bundle only ships Weimer-96
      (`wei96.cofcnts`); W05 files live in `WAM-IPE_DATA/WAM_FIX/WAM_gh_l150/`
      (`global_idea_coeff_W05*.dat`) — copied into the run dir.
- [x] Run 2 → died in init: `IPE_Model_Class.F90:373 Failed to read dataset
      /apex/o_plus_density`. **Cause: the tar-extracted `IPE_State.apex.201303160000.h5`
      was a 1.8 KB stub** (bad tar bundle), not the 3.27 GB file. NOT a format mismatch
      (all state files across 2013–2024 are 3275436344 B = stable format).
      `convert.py` in `IPE_FIX/` is only an `IPE_Grid.h5`→NetCDF3 helper, not relevant.
- [x] Fix: `cp WAM-IPE_DATA/IPE_FIX/IPE_State.apex.201303160000.h5 .` (real file);
      `IPE_Grid.h5` from the tar was fine (3.4 GB).
- [x] Run 3 → init OK, entered time loop, "Calling Dynamo E field 2013 03 16 00:00",
      then a burst of `IPE001: WARNING IPE_Plasma_Class.F90:906 "GHGM convection too
      far"` and **SIGSEGV (exit 174)** — ranks 2–39 segfault, 0–1 hang in `PMPI_Waitall`.
      lp index reaches 151 (`PERP_TRANSPORT_MAX_LP`), warning path doesn't clamp → OOB.
- [x] Run 4 → **`DYNAMO_EFIELD=F`: runs.** (empirical Weimer high-lat potential only)
- [ ] Let it finish; inspect outputs (`IPE_State.apex.20130316003000.h5` /+0100, geographic
      neutral files). `ls -la`, `tail ipe.*.out`.
- [ ] Post-process (`IPE/scripts/post.py`); eyeball NmF2/hmF2/TEC.
- [ ] **Investigate the dynamo segfault** (George's area): is it the IC/grid/MSIS-neutral
      mismatch, or the unclamped `convection too far` path at `IPE_Plasma_Class.F90:906`?
      Try: a consistent state+grid pair from one Zhuxiao run dir; `--enable-debug` build
      for a real traceback; smaller `TIME_STEP`.

_Path A (compset harness: `gmake app=standaloneIPE build` + `scripts/compsets/user.config`
+ `./submit.sh`, `MODE=standaloneIPE`, `NPROCIPE=40`) still the intended sustainable
workflow — do once Path B produces a clean run._

### Phase 4 — Reproduce reference
- [ ] Get Zhuxiao's reference standalone-IPE output for March 2013.
- [ ] Run the same case; diff key fields; document tolerances (compiler/stack drift).

### Phase 5 — Development
- [ ] Enumerate concrete dev tasks (§4) — George to describe.
- [ ] Per task: feature branch off `develop`, implement, test vs baseline, document.

## 4. Development Task Backlog
_(to be filled once George describes the work — expected around the Apex/IGRF field and
electrodynamics: `IPE/src/ipelib/dynamo/`, `empirical_efield/`)_
- [ ] **IPE grid rework** (future) — `IPE_Grid.h5` is 2019-vintage, IPE-specific; related
      to but distinct from the GIP grid (`generate_grid` project). Deferred until after
      first runs.
- [ ] TBD

## 5. Running Threads

| Thread | Goal | Status |
|--------|------|--------|
| build-ipe | Standalone IPE builds + installs on HERA (autotools) | ✅ done |
| run-ipe   | First run (Path B) — **runs end-to-end**, incl. a full 24h March-2013 run (exit 0) | ✅ done |
| local-ipe | Local (WSL) build of IPE physics libs for grid/algorithm analysis — see `ipe-local` project | new |
| grid      | IPE grid rework (future; see `generate_grid` project) | not started |

## 6. Key References
- Super-repo: https://github.com/NOAA-SWPC/GSMWAM-IPE (branch `develop`)
- IPE submodule: https://github.com/NOAA-SWPC/IPE
- Wikis: GSMWAM-IPE `/wiki` (thin); IPE `/wiki/IPE-Quick-Start-Guide`
- HERA / RDHPCS: https://rdhpcs.noaa.gov
- Local docs: `NOTES.md` (context), `BUILD_HERA_IPE.md` (build recipe)

## 7. Decisions Log
- 2026-09-02 — Project folder created, separate from EMU Morpheus (`~/NOTES.md`).
- 2026-09-02 — Repo `NOAA-SWPC/GSMWAM-IPE`; NEMS-generation build, not UFS CMake.
- 2026-09-02 — Branch **`develop`** (not `master`/v1.0 — its Hera env is ~2019-era with
  retired modules; develop has the spack-stack port). Direct commits, personal feature
  branch. Predecessor = Zhuxiao Li.
- 2026-09-02 — First target: standalone IPE via the compset harness (Path A). The
  autotools `ipe.x` (Path B) is kept as a fast dev-iteration tool.
- 2026-09-02 — Coupled WAM-IPE + WAM side deferred.

## 8. Next Action
Find an `IPE_State.apex.*` file that the `develop` build reads cleanly (matching HDF5
layout), drop it in `run-ipe-march2013/` as `IPE_State.apex.<INITIAL_TIMESTAMP>.h5`,
resubmit `run.slurm`. Candidates: the Sep-2024 `.nc` + `convert.py`; a `-newermt
2024-01-01` `.h5`; or whatever Zhuxiao says pairs with `develop`. Grid file may need the
same refresh — check if `IPE_Grid.h5` read cleanly (it appeared to).
Everything else in the run dir is in place (grid, W05 coeffs, MSIS/HWM coeffs, f107_kp,
IPE.inp, run.slurm).

## 9. Finding your HERA project/allocation code
`saccount_params` (RDHPCS tool) · `sacctmgr -pn show assoc where user=$USER
format=account,qos,partition` · `groups` · old job scripts / `~/.bashrc` for
`#SBATCH -A` · RDHPCS portal "Manage My Allocations". (Answer here: **swpc**.)
