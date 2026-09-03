# Measuring Game Progress

Digit position answers “how much input has been consumed?” Progression analysis asks a different question: “where is the player relative to a modeled next objective?” Use both, along with game state, when interpreting a run.

## Objective detection and its limits

The project lists 36 progression gates spanning the starter, rival, parcel, badges, key items, roadblocks, and the League. That catalog is broader than the current automatic selector.

The current selector checks party/event/item state for the starter, lab rival, parcel receipt, and parcel delivery/Pokédex. After those, it selects the first missing badge in its configured order; with all badges present it selects the Elite Four/Champion target. It does not independently recognize completion of every listed intermediate gate. The planning document describes intended breadth, not a guarantee of fully implemented story-state detection.

Consequently, an objective can be a useful coarse reference without being the exact next legal action. Use the party, items, badges, and current map to interpret it. Detection never feeds back into button selection.

## Distance through the modeled world

The graph represents tiles with map IDs and coordinates. Walking edges, directed ledges, and warp connections let shortest-path searches measure a route across maps. A ledge cannot be traversed backward simply because two coordinates are adjacent.

`remaining_steps` is the modeled shortest-path cost to one of the active objective's target tiles. Reaching distance zero means reaching a target tile in that graph; it does not prove that a conversation, item exchange, or battle has completed.

The respawn-relative progress calculation is:

```text
progress = clamp(1 - remaining_steps / max(total_steps_from_respawn, 1), 0, 1)
```

For example, a modeled route of 100 steps from respawn and a remaining distance of 40 gives 60%. If the player wanders farther away than the respawn baseline, the displayed fraction is clamped to zero. It is not the probability of success or the percentage of the whole game completed.

Missing world data or unreachable targets must remain unknown/unreachable, not distance zero. Static graph reachability is also not proof that all live story conditions, NPCs, doors, or interaction requirements have been modeled correctly.

## Build the local graph

With `pret/pokered` already checked out under `tools/pokered`:

```powershell
py scripts\build_progression_world.py
py scripts\precompute_progression_distances.py
```

The first command writes `results/progression_world.json`; the second creates the reverse-distance cache. Keep generated map data local. Rebuild the matching cache after changing its source graph, and restart analysis processes that may have cached old data.

## What HDF5 records

The canonical archive is `runs/<run>/progression_distance.h5`, with schema `pi_pokemon_progression_distance_v1`. It records one observation after each pi token, including position in the digit stream, input index, elapsed emulated frames, tile, respawn reference, battle state, reachability, and objective-distance fields when available.

Battle rows retain their basic position and battle marker but skip normal objective-distance computation. Their empty/unknown fields are not zero-distance successes. When resuming, the recorder trims rows after the loaded checkpoint before appending replayed observations.

A separate headless process can append while the reviewer reads. Reads disable HDF5 file locking; this supports observation during charting, not multiple simultaneous writers.

## How the browser presents the archive

| View | Interpretation |
| --- | --- |
| Full HDF5 range | Entire archived digit span, with at most 50,000 evenly sampled browser points for large ranges. |
| Completion markers | First recorded row identifying the next objective; not an exact timestamp between observations. |
| Probability cards | Current-objective, non-battle samples; heuristic estimates rather than validated ETAs. |
| Distance histogram | Current-objective, non-battle, eligible overworld samples in one-step bins. |

The histogram's objective is at zero; remaining distances appear on the negative side. Each bin is divided by the eligible sample count to show sample share. The optional log scale uses a half-sample floor for plotting, and empty bins remain empty. Scientific axis labels do not change the percentages shown in tooltips or the accessible table.

Overworld eligibility includes town/city IDs `0x00–0x0A` and route IDs `0x0C–0x24`. Indoor visits are excluded from this histogram even when they matter to the objective. Do not interpret the plotted distribution as a tally of every archived row: the range, browser sampling, and eligibility filters all matter.

## Do not mix estimator archives with gameplay archives

CUDA progression exports use `parcel_cuda_progression_distance_v1` and expected digit/frame projections. They are not interchangeable with canonical PyBoy HDF5 files. See [Parcel CUDA Model](Parcel-CUDA-Model) and [Results and Interpretation](Results-and-Interpretation) before comparing them.

## Sources

- [Runtime objective selection and world distances](https://github.com/charliekempf/piPokemonRed/blob/main/scripts/progression_world.py)
- [Pathfinding and progress calculation](https://github.com/charliekempf/piPokemonRed/blob/main/scripts/progression_pathfinding.py)
- [Canonical archive recording](https://github.com/charliekempf/piPokemonRed/blob/main/scripts/run_pi_pyboy.py)
- [Graph and histogram contract](https://github.com/charliekempf/piPokemonRed/blob/main/docs/reviewer.md)
- [Progression-gate planning document](https://github.com/charliekempf/piPokemonRed/blob/main/docs/progression_gates.md)
