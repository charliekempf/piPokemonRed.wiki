# Running and Resuming Experiments

A run is a canonical PyBoy trajectory plus the inputs and settings needed to reproduce it. Resume an existing run with the same ROM, digit file, configuration, and emulator construction settings.

For Linux server setup, SSH access, background execution, progress queries, and concurrent runners, see [Oracle Always Free Setup](Oracle-Cloud-Operations).

## Select the configuration and target

From the repository root:

```powershell
py scripts\run_pi_pyboy.py --config config\super_stride.json --digits data\pi_1b_digits.txt --max-digits 1000000 --checkpoint-digits 10000
```

`--max-digits` is an **absolute endpoint**, not additional work. A run currently at 600,000 digits will replay another 400,000 to reach this target. A run already at or beyond 1,000,000 reports that it is complete through its latest checkpoint. Omitting the target uses the full local digit file.

The checkpoint interval must be positive and align to the configuration's token width. For the current two-digit configurations, use an even digit interval. Targets beyond the file end are capped at its length and aligned to a token boundary.

## How run folders are chosen

The runner derives the folder name from the configuration's display name: Super Stride becomes `super_stride`. If that folder already contains an incompatible copied configuration, the resolver uses a configuration-based suffix.

Do not assume an arbitrary `--run-name` creates an isolated experiment: configuration-name resolution takes precedence in the current implementation. Use a separate checkout for an independent copy of an otherwise identical experiment, or deliberately define a separately named tracked configuration when changing input behavior. Do not silently override timing to make an existing manifest pass.

## What is saved

| Location under `runs/<run>/` | Purpose |
| --- | --- |
| `input_config.json` | The configuration associated with the run. |
| `run_manifest.json` | Provenance authority for compatible resume and review. |
| `checkpoints/` | Atomic PyBoy savestate publications, named by consumed digits. |
| `screenshots/` | Local checkpoint previews. |
| `progress.json` | Run progress metadata. |
| `progression_distance.h5` | Optional per-token progression observations. |
| `review_cache/` | Review seek cache. |
| `videos/` | Local video exports. |

These files are ignored local assets. Preserve the manifest with the savestates; a savestate alone does not document the full replay contract.

## Resume and provenance

Repeat the same command with a later absolute target. The runner normally loads the latest checkpoint and resumes from its digit position.

Manifest validation checks the exact ROM, entire digit file, configuration hash, PyBoy version, effective input timing, sound/APU settings, sample rate, and simulation-semantics version. A mismatch is a stop condition, not permission to edit the manifest manually. Restore the correct inputs and environment, or start a deliberately separate run.

Keep `sound_emulated=True`. Audio sampling/output can be suppressed without removing APU emulation. APU changes can alter sound registers and eventually the trajectory. Sample rate is also manifest-bound; the default is 48,000 Hz.

`--adopt-run-manifest` is for an independently audited legacy run that has no manifest. It is not a way to bypass an existing mismatch.

## Record or fill progression samples

The runner records HDF5 progression data by default. Build the map database as described in [Getting Started](Getting-Started) to obtain useful path distances. A missing database does not mean distance zero.

To skip the archive, use `--no-progression-distance`. This changes observation recording, not input selection. If you later want the omitted samples:

```powershell
py scripts\run_pi_pyboy.py --config config\super_stride.json --digits data\pi_1b_digits.txt --max-digits 10000 --checkpoint-digits 1000 --fill-missing-progression-distance
```

This example fills the bounded first run from the getting-started guide. The runner finds the first missing sample, loads a preceding checkpoint or reset, and replays the same input stream. Rows after the loaded checkpoint are trimmed before new rows are appended. This is recomputation, not interpolation; budget time accordingly and do not run two writers against the same run.

## Restarting and stopping

`--fresh` removes the run's generated state before starting from reset. It deletes old checkpoints, previews, HDF5 data, caches, metadata, and exports so stale future checkpoints cannot survive. Use it only when you intend to discard that generated run.

Prefer a fixed absolute target for a bounded run. If a process is interrupted before its next checkpoint, the next resume may repeat the work since the latest saved checkpoint. When managing processes, identify them by command line: a headless simulator contains `run_pi_pyboy.py`; a reviewer contains `review_web.py` or `review_pi_checkpoint.py`. Never stop unrelated Python processes, and stop only the component you intended.

## Sources

- [Runner and configuration resolution](https://github.com/charliekempf/piPokemonRed/blob/main/scripts/run_pi_pyboy.py)
- [APU and checkpoint-provenance decision](https://github.com/charliekempf/piPokemonRed/blob/main/docs/decisions/0002-apu-and-checkpoint-provenance.md)
- [Project operating rules](https://github.com/charliekempf/piPokemonRed/blob/main/AGENTS.md)
- Related: [Using the Web Reviewer](Using-the-Web-Reviewer), [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

## Selecting another input experiment

Super Stride is the default for the runner and reviewer. Statistical Walk remains
available without changing its mapping or timing:

```powershell
py scripts\run_pi_pyboy.py --config config\statistical_walk.json --run-name statistical_walk --digits data\pi_1b_digits.txt --max-digits 10000
```

Use the manifest-bound digit path for an existing run. The default change does
not move or rewrite runs, manifests, checkpoints, or saved sessions. See the
[default-mode decision](https://github.com/charliekempf/piPokemonRed/blob/main/docs/decisions/0003-super-stride-is-the-default-input-mode.md).
