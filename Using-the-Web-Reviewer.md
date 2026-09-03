# Using the Web Reviewer

The reviewer lets you inspect and replay canonical PyBoy state while continuing the same pi-derived inputs. It is also the interface for event searches, progression charts, and headless run extension.

## Launch and choose a checkpoint

```powershell
.\scripts\open_review.ps1
```

Open [the local server](http://127.0.0.1:8765/) in the Codex in-app browser. The launcher prints this address and starts its process in the background. It closes older web/Tk reviewers whose command lines identify them; it does not intentionally stop the headless runner.

| Setting | Default |
| --- | --- |
| Configuration/run | Super Stride / `super_stride` |
| Digit file | `data/pi_1b_digits.txt` |
| Starting checkpoint selection | Penultimate playable checkpoint |
| Playback | Paused, requested speed 10× |
| Digit limit | Full available digit file |
| Sound sample rate | 48,000 Hz |

The full-file limit is aligned down to a complete input token. A saved reviewer
position is restored only when it belongs to the selected run and its copied
configuration is compatible. A remembered Statistical Walk session cannot replace
Super Stride. Explicit `-Checkpoint` / `--checkpoint` values (including
`penultimate`) and direct `--digits-consumed` choices override restoration.
Missing or malformed saved state is ignored; manifest validation still applies.

To select Statistical Walk explicitly, use
`.\scripts\open_review.ps1 -RunName statistical_walk -Config config\statistical_walk.json`.
For an existing run, select the exact digit file recorded in its manifest with
`-Digits`; the default file is not a migration of older runs.

```powershell
.\scripts\open_review.ps1 -Checkpoint latest -Speed 1
.\scripts\open_review.ps1 -Checkpoint 9000 -MaxDigits 10000 -Speed 1
```

The second example assumes the 9,000-digit checkpoint from [Getting Started](Getting-Started) exists. A numeric checkpoint must identify an existing savestate. When only one eligible checkpoint exists, penultimate selection falls back to that checkpoint.

## Playback and inspection

Press Pause/Resume to toggle playback. Pause takes effect after the current held/released input cycle, before the next input begins. The speed control ranges from 0.1× through 1000× to Unlimited. Requested speed and measured throughput are different: the host may not sustain the requested multiplier. Use 1× when listening to audio.

Inspect the input window, party, player information, and objective panel together. A large digit count can coexist with little story progress. Party health, bag contents, and badges provide context that a distance trace alone cannot show.

The audio button controls output. Long seeks or simulations mute output while buffering; canonical APU emulation remains enabled.

## Seeking, rewinding, and event search

Rewind uses in-memory savestate snapshots. Long fast-forwards and arbitrary seeks use a separate headless PyBoy instance to replay the real inputs, then transfer the resulting state back and pause. An arbitrary target starts from the nearest preceding checkpoint, so a sparse checkpoint archive can make a seek expensive.

After a backend fast-forward, automatic rewind-snapshot capture stays disabled for that reviewer session because saving after reloading backend state can hang PyBoy. Do not assume every newly visited point will become an in-memory rewind snapshot.

Event Finder searches for battle events, location changes, items, levels, evolutions, and blackouts within a digit limit. Set a bounded search range when exploring an unfamiliar archive. Event detection observes the trajectory; it does not choose better inputs.

## Charts and HDF5 warp

The progression graph initially requests the full HDF5 range. Change the range to inspect a smaller interval and use Generate to reload it. Large archives are sampled for the browser; [Measuring Game Progress](Measuring-Game-Progress) explains what the displayed points and histograms mean.

HDF5 lowest-distance warp chooses the earliest eligible non-battle row with the minimum valid distance for the active objective, then seeks to that point and pauses. It is an archive inspection operation, not a teleport added to the forward simulation.

## Extend the actual run

In the Headless Simulator panel, choose an absolute digit target and checkpoint interval. The UI's default interval is 10,000 digits; the command-line runner defaults to 1,000,000. Enable recording or Fill missing HDF5 ranges as needed. The latter can replay earlier inputs even when newer savestates exist.

Headless extension and reviewer seeking use separate processes. Track charting progress in the panel and avoid launching a second writer for the same run. Stopping charting should not stop the reviewer.

## Export a clip

In Video Export, enter start/end digit positions, select a preset, and click Export. Presets include MP4, AV1 grayscale variants, FFV1 grayscale, and ProRes 422 HQ. Export needs the corresponding local ffmpeg support and stores output under the run's `videos/` directory. Generated clips are local assets, not wiki attachments.

## Sources

- [Reviewer operations](https://github.com/charliekempf/piPokemonRed/blob/main/docs/reviewer.md)
- [Launcher](https://github.com/charliekempf/piPokemonRed/blob/main/scripts/open_review.ps1)
- [Server, startup, and session restoration](https://github.com/charliekempf/piPokemonRed/blob/main/scripts/review_web.py)
- [Current UI controls](https://github.com/charliekempf/piPokemonRed/blob/main/web/review/index.html)
- Related: [Running and Resuming Experiments](Running-and-Resuming-Experiments), [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
