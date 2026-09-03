# Architecture and Performance

The project separates faithful gameplay from observation and statistical estimation. PyBoy savestates and game state are authoritative; charts and CUDA models explain or approximate behavior without replacing the emulator.

## Main components

```mermaid
flowchart TD
    C[Tracked config and digit file] --> H[Headless PyBoy runner]
    H --> S[Canonical checkpoints and manifest]
    H --> A[HDF5 progression archive]
    S --> R[Reviewer PyBoy session]
    S --> Q[Separate PyBoy seek worker]
    Q --> R
    A --> G[Browser progression charts]
    R --> U[Playback and game inspection]
    C --> M[Config metadata for CUDA estimator]
    M --> X[Statistical trial outputs]
```

The CUDA branch uses configuration metadata; it does not consume the canonical digit stream. There is no estimator-to-savestate transfer.

| Component | Responsibility |
| --- | --- |
| Headless runner | Replay fixed inputs, save canonical checkpoints, append optional progression observations. |
| Reviewer server/session | Serve controls and rendered gameplay, expose inspection and replay operations. |
| Seek worker | Replay a requested interval independently and return state to the reviewer. |
| Progression worker/graph | Calculate and present objective distances without blocking state polling. |
| CUDA utility | Run seeded simplified-model trials and export statistics. |

## Why PyBoy is canonical

Alternative emulators and recompilers have been investigated. Faster logical updates are not a substitute for the same Pokémon Red behavior. The accepted decision therefore supports only PyBoy for simulation, checkpointing, rendering, and review.

Gen1Recomp changed gameplay materially. Gambatte was the closest tested cartridge-emulator alternative but did not pass long-run trajectory validation. SameBoy and static recompilers remain historical comparison subjects. Reopening backend selection requires an explicit project decision and matched fidelity evidence, not merely a promising FPS number.

## The APU is part of game behavior

Disabling audio processing once appeared to be a headless speed optimization. Matched replay showed that disabling the APU changes sound-register behavior and can eventually alter the trajectory. Canonical runs now keep `sound_emulated=True` even when output and sampling are suppressed.

The run manifest binds the exact ROM and digits, configuration, PyBoy version, timing, APU/output settings, sample rate, and simulation semantics. Checkpoints are published atomically. These constraints make incompatible resumes fail rather than silently mixing experimental conditions.

## Process boundaries matter

Headless charting and reviewer seeking must use separate emulator instances/processes. The reviewer can read HDF5 while a headless writer appends, but this is not a license for concurrent writers.

Progression pathfinding runs outside the regular state-polling path so expensive graph work does not freeze basic playback controls. Large archives are reduced to compact browser payloads; the underlying archive remains available for analysis.

## Reading the historical performance reports

| Report | What it establishes | Important limit |
| --- | --- | --- |
| [Libretro comparison](https://github.com/charliekempf/piPokemonRed/blob/main/docs/libretro_core_performance.md) | Relative throughput of the tested PyBoy, Gambatte, and SameBoy interfaces. | The historical PyBoy baseline disabled APU emulation; it is not a current canonical-performance claim. |
| [PyBoy native-build benchmark](https://github.com/charliekempf/piPokemonRed/blob/main/docs/pyboy_native_build_benchmark.md) | The measured size of an AVX2/PGO opportunity on one workload. | It used PyBoy 2.7.1 and disabled APU emulation; it does not authorize a dependency upgrade or current-run speedup. |
| [Gen1Recomp benchmark](https://github.com/charliekempf/piPokemonRed/blob/main/docs/gen1recomp_mstan_performance.md) | Experimental recompiler throughput. | Material gameplay differences invalidate it as the canonical path. |
| [Native approach comparison](https://github.com/charliekempf/piPokemonRed/blob/main/docs/native_red_performance_comparison.md) and [GB Recompiled benchmark](https://github.com/charliekempf/piPokemonRed/blob/main/docs/gbrecompiled_performance.md) | Historical feasibility evidence. | Different execution models/workloads require careful interpretation. |

The September 1 APU decision supersedes any suggestion in older benchmark commands that disabling sound emulation is a supported production setting. Keep historical records as evidence of the experiment that was actually run.

## Evaluating a proposed optimization

1. Identify one canonical savestate and a fixed input interval.
2. Run baseline and candidate with identical manifest-bound settings.
3. Compare resulting emulator and game state, including frame/input positions and relevant gameplay state.
4. Measure throughput only after explaining any state differences. A test-suite pass or an FPS gain alone is not sufficient.
5. Record the environment, interval, and limitations alongside the result.

This wiki does not endorse a new speedup. The supported version remains the repository's pinned PyBoy 2.7.0.

## Sources

- [Canonical-backend decision](https://github.com/charliekempf/piPokemonRed/blob/main/docs/decisions/0001-pyboy-is-the-canonical-backend.md)
- [APU and provenance decision](https://github.com/charliekempf/piPokemonRed/blob/main/docs/decisions/0002-apu-and-checkpoint-provenance.md)
- [Reviewer process contract](https://github.com/charliekempf/piPokemonRed/blob/main/docs/reviewer.md)
- [Agent/development rules](https://github.com/charliekempf/piPokemonRed/blob/main/AGENTS.md)
- Related: [How Pi Controls Pokémon](How-Pi-Controls-Pokemon), [Results and Interpretation](Results-and-Interpretation).
