# How Pi Controls Pokémon

The experiment transforms a fixed digit file into a fixed sequence of physical button presses. Given the same canonical starting state, configuration, timing, and emulator settings, replay is intended to reproduce the same trajectory.

```mermaid
flowchart TD
    D[Local pi digit file] --> T[Read the next token]
    C[Tracked configuration] --> M[Choose button and repetitions]
    T --> M
    M --> F[Press and release frames]
    F --> E[PyBoy game state]
    E --> O[Checkpoints and observations]
```

There is no feedback arrow from observations to button selection. A battle, menu, or promising position cannot change the next input.

## Tokens and timing

All three currently tracked configurations consume two digits per token. A token such as `54` is interpreted according to the selected configuration; it is not two independent button presses.

One input cycle holds the selected button for `on_frames`, then releases it for `off_frames`. For an action repeated `r` times:

```text
frames advanced = r × (on_frames + off_frames)
```

A repeated direction is still one physical button. It does not become a route, menu macro, or sequence of different buttons. Actual tile movement depends on the game's state, collisions, and timing.

## Super Stride

The default [Super Stride](https://github.com/charliekempf/piPokemonRed/blob/main/config/super_stride.json) mode uses the first digit to select the action:

| First digit | Action |
| --- | --- |
| `0–1` | Up |
| `2–3` | Down |
| `4–5` | Left |
| `6–7` | Right |
| `8` | A |
| `9` | B, except the full token `99` selects Start |

For directions, the second digit selects one through ten cycles: zero means one, nine means ten. Each cycle holds for four frames and releases for thirteen. A, B, and Start use one cycle.

For example, `03` schedules four Up cycles, or 68 frames. `89` schedules A once, or 17 frames. `99` schedules Start once. A wall may prevent movement during every directional cycle; the token still consumes the scheduled time.

## Statistical Walk

The optional [Statistical Walk config](https://github.com/charliekempf/piPokemonRed/blob/main/config/statistical_walk.json) holds for two frames and releases for one:

| Token range | Button | Share of the 100 possible tokens |
| --- | --- | ---: |
| `00–53` | A | 54% |
| `54–63` | Up | 10% |
| `64–73` | Down | 10% |
| `74–83` | Left | 10% |
| `84–93` | Right | 10% |
| `94–98` | B | 5% |
| `99` | Start | 1% |

For example, the hypothetical input text `546499` produces Up, Down, then Start. Each consumes three frames, for nine frames total. These percentages describe the mapping's token allocation; they are not a measurement of a particular finite pi segment.

## Super Walk

[Super Walk](https://github.com/charliekempf/piPokemonRed/blob/main/config/super_walk.json) uses four held frames and thirteen release frames per token. Each direction receives 18% of the token space, A receives 14%, B receives 13%, and Start receives 1%. Every token schedules one cycle.

That is a different input experiment, with different mapping and timing. Its digit totals and observed outcomes should not be treated as interchangeable with Statistical Walk.

## What “blind” means

Game state is available for checkpoint validation, logging, objective detection, and review. It cannot choose, alter, or schedule the search inputs. Any checkpoint targets or experimental reset schedules must be fixed before a run rather than selected from live progress.

Watching a replay or seeking to an interesting point is an inspection operation. It does not authorize replacing the canonical forward input stream with manual winning moves.

## What determinism requires

Matching button names alone is insufficient. The ROM, exact digit file, configuration, timing, PyBoy version, audio processing settings, and initial savestate all matter. Muting output differs from disabling the APU; canonical runs keep `sound_emulated=True`.

The [runner and canonical parser](https://github.com/charliekempf/piPokemonRed/blob/main/scripts/run_pi_pyboy.py) implement these mappings. Read [Running and Resuming Experiments](Running-and-Resuming-Experiments) for provenance, or [Architecture and Performance](Architecture-and-Performance) for why emulator settings are part of the contract.
