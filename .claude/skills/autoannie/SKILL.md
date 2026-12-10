---
name: autoannie
description: Run, monitor and debug ANNIE EventBuilding (EB) and BeamCluster (BC) grid production with autoANNIE (master_script.py, jobsub_lite, dCache). Use for submitting runs, held/idle jobs, transfers, summaries, corrupt part files and resource tuning.
---

# autoANNIE

autoANNIE runs ANNIE data processing on the Fermilab grid (jobsub_lite):

| Mode | Input | Output |
|---|---|---|
| 1 - EventBuilding (EB) | RAWData | ProcessedData |
| 2 - BeamCluster (BC) | ProcessedData | BeamCluster ROOT trees (+ LAPPD / MRD filtered data) |

- Repo: github.com/ANNIEsoft/autoANNIE
- Run from a clone in `/pnfs/annie/scratch/users/<user>/<clone>/` with `python3 master_script.py`.
- Always verify numbers (memory, disk, paths) in the code; values below can drift.

---

## 1. Layout

```
master_script.py              user settings at the top; EB and BC main loops
lib/helper_script.py          run list + checks (raw, SQL/DLS), queue (my_jobs, my_jobs_BC, jobs_gone),
                              missing_scratch, missing_after_transfer (R<run>_summary.txt),
                              BC helpers (BC_breakup, check_root_*, which_ones_to_resub_BC, LAPPD_pedestal),
                              clearScratch, ifdh_rm, wait, log_error
lib/automated_submission.py   EB: split a run into jobs, write scripts, submit (missing='n' initial, 'y' resub)
lib/submit_jobs.py            writes grid scripts - EB: submit_grid_job / grid_job / run_container_job;
                              BC: submit_BC / grid_BC / container_BC. EB memory + lifetime set here.
lib/monitor_jobs.py           memory/disk monitor (thread in master_script, or standalone)
lib/copy_grid_output.sh       EB scratch -> persistent (ProcessedData, LAPPDTree, offsetFitResult); skips existing
lib/merge_it.sh               runs lib/mergeBeamTrees.C in singularity; result -> BeamCluster/
BeamCluster/BC_copy.sh        merged BC / LAPPD trees + FilteredAllLAPPDData / FilteredMRDData -> persistent
lib/run_trig.sh, run_beamfetcher.sh   PreProcessTrigOverlap / BeamFetcherV2, run locally before EB
lib/ifdh.sh                   wrapper: setup ifdhc; exec ifdh
scripts/                      check_run_status.py, copy_runs.py, missing_scratch.py, is_transferred.sh,
                              manual_merge_and_transfer_BC.sh, tarball_create_script.py
```

## 2. Paths (all set at the top of master_script.py)

| What | Location |
|---|---|
| Local ToolAnalysis | `/exp/annie/app/users/<user>/<TA_folder>` (runs TrigOverlap/BeamFetcher; same tree is tarred for the grid) |
| Raw data | `/pnfs/annie/persistent/raw/raw/<run>/RAWDataR<run>S0p<N>` |
| Scratch output | EB `/pnfs/annie/scratch/users/<user>/<grid_output>/<run>/`, BC `<grid_output>/beamcluster/<run>/` |
| Persistent output | `<processed_path>/processed_EBV2/R<run>/`, `BeamClusterTrees/` (+ `LAPPDBeamClusterTrees/`), `LAPPD_EB_output/{LAPPDTree,offsetFit}/R<run>/`, `processed_EBV2_LAPPDFiltered/`, `processed_EBV2_MRDFiltered/` |
| Shared inputs (read-only) | `/pnfs/annie/persistent/processed/{trigoverlap,BeamFetcherV2,LAPPD_Pedestals_corrected}/` |
| Run list | runs must be in `ANNIE_SQL_RUNS.txt` (from the DAQ run DB, see README) |

- `data_path` (BC input) can point to a different area than `processed_path` (BC output), e.g. read production data, write test trees to a user area.
- A wrong path silently changes what is skipped or copied. Check paths before every start:
  `grep -nE "^(grid_output|processed_path|processed_data_path|data_path) *=" master_script.py`

## 3. How EventBuilding works

- Run types: beam, beam_39 (LAPPD PPS 1), cosmic, AmBe, LED, laser.
- MRD daylight-saving flag: `read_SQL` compares run times in `ANNIE_SQL_RUNS.txt` with DST dates hardcoded in `helper_script.py` (up to 2027).
- TrigOverlap and BeamFetcher files are made locally first if missing.
- Each job reads 3 parts (beam) or 1 (others), plus 2 overlap parts. A job returns outputs only if all its parts were processed.
- `my_jobs()` runs jobsub_q; a run is "finished" when it has no Idle/Running jobs. **Held jobs are not counted** - the loop carries on without them.
- Missing parts are resubmitted as 1-part jobs, at most **2 rounds per run per master_script session**. Then `copy_grid_output.sh` transfers and `missing_after_transfer` writes `R<run>_summary.txt`.

## 4. How BeamCluster works

- Works on ProcessedData in chunks of `BC_job_size` files.
- Per chunk: BeamClusterAnalysis -> `.ntuple.root`; for beam also LAPPDProcessedFilter -> FilteredAllLAPPDData / FilteredMRDData, then a second BC pass on the filtered file -> `.lappd.root`.
- Pedestal tarball from `LAPPD_pedestal(run)`.
- Merge: `mergeBeamTrees.C` joins chunk files (fast clone) and renumbers eventNumber 0..N-1. The merged file is copied to persistent by `BC_copy.sh`.
- A run with missing chunks after 2 resubmissions is **not merged or transferred** (a partial merge would look complete).
- Runs with no LAPPD events: the filtered pass has no input ("No input file names!") and writes a LAPPD tree with **one all-zero entry**. Treat a 1-entry LAPPD tree as "no LAPPD data".

## 5. Restart safety

master_script can be stopped and restarted:
- EB start-up skips runs complete in persistent (all raw part numbers + summary). BC start-up skips runs whose merged tree is already in persistent.
- Runs with jobs already in the queue are not resubmitted (prevents duplicates).
- Finished runs are skipped in later passes (EB `resubs == -1`, BC `BC_resubs == -2`); each BC run counts once toward completion.
- If jobsub_q returns no job table (service down, expired login), master_script stops with an error instead of acting on "no jobs". Restart when jobsub_q works.
- Existing files and summaries in persistent are never overwritten (dCache can't overwrite).
- Each restart gives incomplete runs 2 new resubmission rounds: keep known-problem runs out of `runs.list` (e.g. `grep -vxFf runs_problem.list runs_all.list > runs.list`).
- Code changes only take effect after a restart; idle jobs keep the settings they were submitted with.

## 6. Memory/disk monitor (lib/monitor_jobs.py)

- One jobsub_q call per check; per job (MB): memory = ResidentSetSize_RAW (fallback MemoryUsage) vs RequestMemory, disk = DiskUsage_RAW vs RequestDisk, held = JobStatus 5.
- Job names: `EB_R<run>_p<a>-<b>`, `BC_R<run>_p<a>-<b>` (run key = plain run number), `DQ_R<run>` (key `DQ_<run>`).
- Every `monitor_interval` minutes: prints jobs that are HELD or >= 90%, keeps each job's peak.
- `save_run(run)` writes `<outdir>/<run>/MemDisk_R<run>.summary` before transfer/merge; `stop()` writes the rest and prints max tables + histograms.
- Standalone: `python3 lib/monitor_jobs.py [user]`.
- The HELD table may include jobs seen earlier in the session; check the current queue with condor_q.

## 7. Resources (target 70-80 % of request at peak; verify in code)

| | EB | BC |
|---|---|---|
| Per job | 3+2 parts (resub 1+2) | `BC_job_size` processed files |
| Memory | 6000 MB + 2000 grace (submit_jobs.py) | submit_BC (raise if chunks go over) |
| Disk | automated_submission.py (both blocks) | master_script `disk_space_factor` |
| Lifetime | `lifetime` in submit_jobs.py (6 h) | submit_BC |
| Typical peak | memory ~3-5 GB, disk ~7-8 GB | depends on chunk size |

- Memory holds look different onsite (code 34/102, "Docker job has gone over memory limit")
  and offsite (code 26/1). The onsite limit appears to include the grace memory
  (BC: 2000 + 2000 grace -> 4000 MB limit); auto-release behaviour onsite is unverified.
- A BC chunk using far more disk/memory than its neighbours usually contains a corrupt input part (section 9), not a resource problem.

## 8. Held / idle jobs

Check reasons:
```
condor_q -G annie -constraint 'Owner=="<user>" && JobStatus==5' -af Args HoldReasonCode HoldReasonSubCode MATCH_EXP_JOB_GLIDEIN_Site
```

| Code / subcode | Meaning | Action |
|---|---|---|
| 26 / 8 | run time > lifetime | slow site or slow run: 1-part resubmission, longer lifetime, or exclude the site |
| 26 / 1 | memory (offsite) | start-of-run spike or corrupt input |
| 34 / 102 | memory (onsite Docker limit) | raise request for those parts |
| 26 / 2 | disk | larger disk, or corrupt input (BC) |
| 12 / 2 | output transfer failed | if many at one site, add it to `--blacklist` |

- Many holds at one site -> blacklist it in `lib/submit_jobs.py` (EB and BC). Past problem sites: UChicago (output transfer), Colorado (time-outs).
- Jobs idle with nothing running: check `condor_q -better-analyze <id>`; try onsite (`usage_model=DEDICATED,OPPORTUNISTIC`) or both; open a Service Desk ticket if offsite gives no slots.

## 9. Corrupt ProcessedData parts

- Symptom: `LoadANNIEEvent` prints `gzip error: iostream error` or `std::bad_alloc`, then retries the same entry forever; later tools run on empty events and the tree maker keeps writing empty entries. BC jobs hang or are held for disk.
- Cause: a broken compressed block written by EB (raw parts pass `gzip -t`). Root cause unknown; seen offsite and onsite. Rate roughly 0.3-1 % of parts.
- Detect without ToolAnalysis: `gzip -t <file>` (read-only; fails with `crc error` / `length error` on corrupt files). Always keep the `-t`.
- Find which part a BC chunk choked on: the last `Loading new file` line before the first error in its `logfile_BC_*.txt`.
- Handle:
  1. Move the file to `processed_EBV2/bad_parts/R<run>/`.
  2. Move its scratch copy aside (`<run>/bad/`), otherwise the next transfer copies it back.
  3. Delete affected BC chunk files and the run's merged files, then rerun BC for that run.
- Recovery later: with the scratch copy moved aside, a normal master_script EB run resubmits that part as a 1-part job. Check the new file with `gzip -t`.

## 10. dCache and storage gotchas

- dCache can't overwrite or append: never `cp` over an existing persistent file; summaries are written once.
- A command on `/pnfs` stuck in state `D` (`ps -o stat`) is waiting on dCache; `kill -9` can't end it. Wait, or open a dCache ticket with the path.
- Writing to `/pnfs` from scripts can fail briefly ("Permission denied" on a just-written submit script); the job is then not submitted even if the log says "sent" - resubmission covers it.
- Scratch is purged (LRU): transfer finished runs to persistent promptly.
- Avoid deleting in persistent. Use full paths, run risky commands with `timeout`, and test files with `cat "<dir>/.(get)(<file>)(locality)"` before acting.

## 11. Credentials and housekeeping

- Before long runs: `kinit` (renew daily with `kinit -R`), then `htgettoken`. An expired ticket causes a 401 / OIDC prompt and a crash.
- Run master_script inside tmux; gpvm reboots end tmux sessions (grid jobs continue).
- Only one master_script per run list; never two instances on the same runs.
