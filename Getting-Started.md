# Getting Started

This walkthrough uses PowerShell on Windows and creates a short, bounded Super Stride run. It assumes a new checkout without an existing `super_stride` run. If you already have checkpoints, read [Running and Resuming Experiments](Running-and-Resuming-Experiments) first; a smaller digit target will not restart that run.

Prefer to run on a cloud server? Follow [Oracle Always Free Setup](Oracle-Cloud-Operations) for the complete Windows-to-Ubuntu walkthrough, including account creation, SSH, installation and charting.

## 1. Prepare the checkout

Install Python with the `py` launcher and Git, then obtain the source:

```powershell
git clone https://github.com/charliekempf/piPokemonRed.git
Set-Location piPokemonRed
py -m pip install -r requirements.txt
```

Run subsequent commands from the repository root. The requirements pin PyBoy to 2.7.0. Keep that version when creating or resuming canonical checkpoints.

## 2. Provide the local input files

Place your legally obtained Pokémon Red ROM at:

```text
roms/Pokemon - Red Version (USA, Europe) (SGB Enhanced).gb
```

Place your pi digit stream at `data/pi_1b_digits.txt`. The filename is the local convention, not a guarantee of its size. The file should contain ASCII decimal digits without a decimal point, separators, or internal line breaks. The runner strips surrounding whitespace and consumes the supplied content in order; it does not decide whether to include the leading `3` for you. Keep the exact file unchanged for the life of the run.

Check the paths before starting:

```powershell
Test-Path 'roms/Pokemon - Red Version (USA, Europe) (SGB Enhanced).gb'
Test-Path data\pi_1b_digits.txt
```

The repository does not include either file. Do not replace a digit file underneath an existing run, even if the replacement has the same prefix: provenance binds its full hash.

## 3. Run a small first experiment

```powershell
py scripts\run_pi_pyboy.py --config config\super_stride.json --digits data\pi_1b_digits.txt --max-digits 10000 --checkpoint-digits 1000 --no-progression-distance
```

This runs up to an absolute target of 10,000 digits, or the available file length if shorter. It saves checkpoints every 1,000 digits. The final target is aligned to the two-digit token boundary. The optional `--no-progression-distance` keeps this first test independent of the progression map database; it does not change the pi inputs or disable APU emulation.

Look under `runs/super_stride/` for the manifest, copied input configuration, progress metadata, checkpoints, and screenshots. If the program reports that the target is already complete, it has found an existing run. Do not add `--fresh` just to silence that message: it deletes generated run data.

## 4. Inspect the result

```powershell
.\scripts\open_review.ps1 -MaxDigits 10000
```

Open [the local reviewer](http://127.0.0.1:8765/) in the Codex in-app browser. The launcher starts a local server and prints the address; it does not automatically open an external browser. Playback starts paused at 10×. Press Pause/Resume to play.

The default input mode is Super Stride. Startup restores a saved position only for this selected run with a compatible copied configuration; otherwise it uses the penultimate playable checkpoint, leaving room to advance toward the newest one. Explicit `-Checkpoint` values (including `penultimate`) override that restoration. Use `-Checkpoint latest` to open the latest checkpoint explicitly. At the 10,000-digit cap there may be no remaining input to play from that final checkpoint.

## 5. Enable progression analysis when needed

Distance analysis needs a local `pret/pokered` source checkout. If `tools/pokered` does not already exist:

```powershell
git clone https://github.com/pret/pokered.git tools\pokered
```

Build the graph and optional reverse-distance cache:

```powershell
py scripts\build_progression_world.py
py scripts\precompute_progression_distances.py
```

These create ignored files under `results/`. Later runs record HDF5 samples by default. To fill the short run's missing samples, use the replay workflow in [Running and Resuming Experiments](Running-and-Resuming-Experiments).

## Sources and next steps

- [Pinned requirements](https://github.com/charliekempf/piPokemonRed/blob/main/requirements.txt)
- [Runner arguments and input loading](https://github.com/charliekempf/piPokemonRed/blob/main/scripts/run_pi_pyboy.py)
- [Reviewer launcher](https://github.com/charliekempf/piPokemonRed/blob/main/scripts/open_review.ps1)
- [Map extractor](https://github.com/charliekempf/piPokemonRed/blob/main/scripts/build_progression_world.py)
- Next: [How Pi Controls Pokémon](How-Pi-Controls-Pokemon) and [Using the Web Reviewer](Using-the-Web-Reviewer).
