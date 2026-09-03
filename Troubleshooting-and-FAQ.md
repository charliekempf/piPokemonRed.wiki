# Troubleshooting and FAQ

Start by identifying the component that failed: headless runner, reviewer, progression analysis, or CUDA estimator. Keep the command, error message, configuration path, and relevant digit/checkpoint position. Do not post ROMs, credentials, savestates, or private local paths in a public issue.

## Setup and input problems

| Symptom | What to check |
| --- | --- |
| `py` is not found | Install Python with the Windows launcher, then reopen PowerShell. |
| Missing Python module | Run `py -m pip install -r requirements.txt` with the same interpreter used to launch the script. |
| ROM not found | Check the configured path. The reviewer can show a Load ROM panel; the headless runner needs the file present first. |
| Invalid digit/token conversion | The file should contain ASCII digits without an embedded decimal point, commas, or line breaks. Fix input preparation before starting a new run. |
| Target appears shorter than requested | Targets are capped by the available digit file and aligned to whole tokens. |
| “Already complete” | The target is absolute and the existing checkpoint is already at or beyond it. Choose a later target to extend the run. |

Use [Getting Started](Getting-Started) for a bounded first run. If the default configuration already has valuable checkpoints, use a separate checkout for an independent trial rather than deleting those checkpoints.

## Manifest mismatch or incompatible savestate

A mismatch can come from changed ROM/digit bytes, configuration, emulator version, timing, APU settings, sample rate, or simulation semantics. Restore the environment and inputs associated with the run. Do not edit hashes or bypass the check.

An apparently harmless change can matter: appending digits changes the full file hash, and muting audio output is different from removing APU emulation. An arbitrary `--run-name` is not guaranteed to isolate a run because the current resolver derives its name from the configuration.

`--adopt-run-manifest` is only for a legacy run without a manifest after an independent audit. `--fresh` removes generated state; neither is a general-purpose repair command. See [Running and Resuming Experiments](Running-and-Resuming-Experiments).

## Reviewer problems

**The browser did not open.** The PowerShell launcher starts the local server and prints a URL. Open [http://127.0.0.1:8765/](http://127.0.0.1:8765/) in the Codex in-app browser.

**The server is unavailable.** Check the launch output and whether its process is still running. A port conflict, missing input file, or manifest rejection can stop startup. Do not terminate an unrelated process merely to free the port.

**A numeric checkpoint cannot be found.** It must exist in the selected run. Use `-Checkpoint latest` to select the latest eligible checkpoint, or use the actual saved digit count. Penultimate falls back to the only checkpoint when necessary.

**The start position differs from the expected default.** The reviewer restores a saved position only for the selected run with a compatible copied configuration. It cannot switch Super Stride to a remembered Statistical Walk run. Launch with an explicit checkpoint (even `-Checkpoint penultimate`) or direct `--digits-consumed` when you need a reproducible inspection point. Malformed saved state is ignored; manifest mismatches still block loading.

**Playback is slower than the slider requests.** Requested speed is a target, not a throughput guarantee. Rendering, host load, and emulator work limit measured speed. Unlimited removes the requested cap; it does not guarantee a particular rate.

**Audio or rewind behaves differently after a long seek.** Output is muted while buffering, and automatic snapshot capture is disabled after backend fast-forward for that session. These behaviors do not mean that the pi input mapping changed.

## Missing or confusing progression data

Build `results/progression_world.json` from the local `tools/pokered` checkout and build the reverse-distance cache as described in [Measuring Game Progress](Measuring-Game-Progress). Missing or unreachable distances are unknown, not successful zero-distance observations.

If an earlier run used `--no-progression-distance`, use Fill missing HDF5 ranges or the corresponding runner flag to replay the missing interval. Do not create invented rows or copy a CUDA archive into the canonical run.

If a histogram looks smaller than the graph, check eligibility: it includes only the current objective, non-battle observations, and eligible overworld maps. Large browser ranges are sampled. Indoor visits and battle rows can matter to gameplay while being excluded from a histogram.

## CUDA issues

- If `nvcc`, Visual Studio C++ tools, CMake, or Ninja is missing, install the matching prerequisite before rebuilding. The build script discovers local tools; it is not a toolchain installer.
- The supplied build targets architecture 86. Check compatibility before using another GPU; a benchmark on one GPU is not a universal launch-tuning recommendation.
- If outputs already exist, choose fresh filenames. Use overwrite only for outputs you intend to replace.
- If an old reader rejects a sample, rebuild/update from the same source revision: version 4 has a 64-bit horizon and 28-byte trial records. A `_v3` JSON summary name does not mean the binary is version 3.
- A short batch with no successes is not necessarily broken. It may be heavily censored. Start with the bounded example in [Parcel CUDA Model](Parcel-CUDA-Model), then interpret the horizon explicitly.

## Common interpretation questions

**Has pi beaten Pokémon Red?** The published canonical milestone is digits consumed. The project does not establish whole-game completion from that count.

**Can the agent choose better moves when it sees a battle?** Not in this blind-input experiment. State is for observation, validation, and success detection, not input selection.

**Does using pi guarantee eventual success?** This project has not established such a guarantee. A finite input file and a particular token mapping do not demonstrate that a winning trajectory will occur.

**Are CUDA “digits” the actual pi trajectory?** No. They are expected counts projected from seeded model commands and configuration probabilities. See [Results and Interpretation](Results-and-Interpretation).

**Why not disable audio processing for speed?** Disabling APU emulation changes behavior and can change the trajectory. Mute output while retaining the canonical APU settings.

## Checks before reporting a code issue

From the repository root:

```powershell
py -m pip install pytest
py -m pytest tests -q
node tests/test_review_graph.js
py scripts\manage_project_docs.py --check
```

Node.js is needed for the JavaScript tests. The explicit `tests` directory avoids collecting downloaded dependency suites under `tools/`. CUDA integration tests skip when their local binary or world data is absent, so report skips honestly.

Useful issue details include the source commit, exact command, error text, PyBoy/Python versions, and whether the failure occurs in a new or resumed run. Relevant sources: [project rules](https://github.com/charliekempf/piPokemonRed/blob/main/AGENTS.md), [reviewer operations](https://github.com/charliekempf/piPokemonRed/blob/main/docs/reviewer.md), and [CUDA guide](https://github.com/charliekempf/piPokemonRed/blob/main/src/ParcelCudaSim/README.md).
