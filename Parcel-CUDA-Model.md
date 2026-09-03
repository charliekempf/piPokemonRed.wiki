# Parcel CUDA Model

The optional CUDA utility runs many reproducible random trajectories through a compact model of the route to Oak's Parcel. It is useful for studying first-passage distributions and occupancy at a scale that would be expensive in a cartridge emulator. It does not create authoritative Pokémon Red state.

## What the model includes

The map joins Pallet Town, Route 1, Viridian City, and Viridian Mart. Movement includes terrain collision, facing, and directional ledges. A valid ledge jump skips an unstandable intermediate tile and lands two coordinates away.

After each successful step onto encounter-enabled grass, an independent probability of `0.00063` resets the player to the Pallet home tile. This is an aggregate model of losing progress, not an explicit encounter or battle simulation. Preserve this baseline unless a deliberate experiment or new calibration evidence justifies changing it.

NPCs, battle choices, menus, dialogue, general warps, and healing are not simulated. Reaching the designated Mart target ends a trial; it does not reproduce the game's full parcel dialogue and inventory transition.

## Inputs and units

Batch mode uses reproducible Philox random trajectories. It does not read the canonical pi digit file. The launcher uses the canonical input parser to derive the selected configuration's movement-token probability, stride distribution, digits per token, and timing.

Directions must have matching stride distributions; supported strides are uniform contiguous ranges from one through ten. Super Stride uses variable strides, while Statistical Walk and Super Walk have a fixed stride of one.

Distinguish these counters:

| Quantity | Meaning |
| --- | --- |
| Scheduled movement presses | Movement budget within commands; a blocked attempt still consumes scheduled movement. |
| Stride commands | Direction/stride selections, potentially scheduling multiple presses. |
| Grass resets | Explicit simulated returns triggered by the grass-reset model. |
| Projected digits | Expected source digits derived from commands and the configuration's movement-token probability. |

`-MaxMovementInputs` limits scheduled movement presses per trial, not the number of stride commands. Trials that reach the limit without success are censored. `nonmovement_inflation` defaults to one and is reserved for additional battle/menu calibration; input mapping is already represented by the resolved configuration.

## Prerequisites and build

The supplied Windows build requires an NVIDIA GPU, the CUDA Toolkit with `nvcc`, Visual Studio C++ tools, CMake 3.28 or newer, and Ninja. It targets CUDA architecture 86. Python dependencies and the local `tools/pokered` map source are also required; see [Getting Started](Getting-Started).

```powershell
.\scripts\build_parcel_cuda.ps1
```

The build script regenerates local world/compact map data and builds `tools/parcel-cuda-sim/build/parcel_cuda_sim.exe`. It does not install the toolchain. Resolve missing prerequisites before running batches.

## Start with a bounded batch

After building, run this small integration example:

```powershell
.\scripts\run_parcel_cuda.ps1 -SkipBuild -Config config\statistical_walk.json -Seed 123 -Runs 128 -MaxMovementInputs 1000 -BatchSize 128 -CommandsPerLaunch 64 -Samples results\parcel_wiki_smoke.bin -Summary results\parcel_wiki_smoke.json -ProgressionHistogram results\parcel_wiki_smoke_histogram.json
py scripts\parcel_cuda_results.py results\parcel_wiki_smoke.bin
py scripts\plot_parcel_cuda_progression_histogram.py --aggregate results\parcel_wiki_smoke_histogram.json
```

This validates a bounded workflow, not the model's completion-time distribution. Many or all trials may be censored at such a short horizon. Existing outputs are protected; choose new filenames on another run, or use overwrite only when deliberately replacing those outputs.

The launcher's production defaults are 10 million trials and a 100-million-movement-press horizon per trial. Do not confuse those with the small example. Batch size and commands per launch tune memory and launch duration without changing a trial's intended result. The large launch groups in an audited run are not universal tuning recommendations.

## Output formats and histogram meaning

Version-4 binary samples have a 136-byte header and 28-byte trial records. The horizon, movement counter, command counter, and reset counter support 64-bit values. The reader retains support for versions 1–3. The native JSON summary's schema name remains `parcel_cuda_summary_v3`; it is separate from the binary version.

Optional aggregate progression histograms count distance after each completed movement command. This is **command-weighted occupancy**: long-lived trials contribute more observations than quick successes. It is neither one position per trial at a fixed horizon nor a distribution of final success times. Indoor and unreachable observations are tracked separately from eligible overworld bins.

Full-resolution progression exports use the distinct `parcel_cuda_progression_distance_v1` HDF5 schema. Preserve that distinction when comparing with canonical PyBoy archives. All maps, binaries, raw records, archives, summaries, and plots stay local under ignored output directories.

## Sources and interpretation

- [Model and audited provenance](https://github.com/charliekempf/piPokemonRed/blob/main/docs/parcel_cuda.md)
- [Build, trace, export, and reproduction guide](https://github.com/charliekempf/piPokemonRed/blob/main/src/ParcelCudaSim/README.md)
- [Launcher and defaults](https://github.com/charliekempf/piPokemonRed/blob/main/scripts/run_parcel_cuda.ps1)
- [Binary reader](https://github.com/charliekempf/piPokemonRed/blob/main/scripts/parcel_cuda_results.py)
- Next: [Results and Interpretation](Results-and-Interpretation).
