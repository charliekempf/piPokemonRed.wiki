# Results and Interpretation

This page summarizes dated, explicitly audited findings. It does not read local run folders to promote newer numbers automatically. A source revision is linked for each audit so later documentation changes do not erase the context of these figures.

## Canonical PyBoy progress: September 1, 2026

| Run | Timing per cycle | Highest verified digits consumed |
| --- | --- | ---: |
| Statistical Walk | Two held frames, one release frame | 196,000,000 |
| Super Walk | Four held frames, thirteen release frames | 12,800,000 |
| Super Stride | Four held frames, thirteen release frames, with directional repetitions | 130,200 |

All use two digits per token. These figures describe input consumed in canonical runs, not probabilities of success, distances traveled, or whole-game completion. The configurations produce different inputs and durations; a larger count is not by itself evidence of a better strategy.

Super Stride is now the default mode, with 130,200 audited gameplay digits. Statistical Walk retains the largest audited input count. This selection change does not update either audit date or any measured result.

Source: [audited project-state record at revision 0aa6b7c](https://github.com/charliekempf/piPokemonRed/blob/0aa6b7c9a749875f1f6fe02abbb6f1001e268351/docs/project_state.json). The [current project state](https://github.com/charliekempf/piPokemonRed/blob/main/docs/current_state.md) remains the authority for later published updates.

## Super Stride CUDA audit: September 2, 2026

This was a simplified first-passage estimator run, separate from canonical PyBoy gameplay. All 100,000 trials reached the target; none was censored. The configured finite ceiling was 100,000,000,000 scheduled movement presses per trial, and every trial finished earlier.

| Measure | Mean | Median | Maximum |
| --- | ---: | ---: | ---: |
| Scheduled movement presses | 345,162,625.10 | 240,018,748 | 4,355,677,773 |
| Stride commands | 62,756,849.99 | 43,637,608 | 791,945,336 |
| Expected baseline pi digits | 156,892,124.96 | 109,094,020 | 1,979,863,340 |

Expected digit percentiles illustrate the tail:

| Percentile | Projected digits |
| --- | ---: |
| 90th | 360,795,736.25 |
| 95th | 470,392,205 |
| 99th | 725,353,549.225 |
| 99.9th | 1,061,518,368.19 |

The audit used seed `7302`, Super Stride's uniform 1–10 strides, movement-token probability `0.8`, two digits per token, four held plus thirteen release frames, grass-reset probability `0.00063`, and nonmovement inflation `1.0`. Binary records were read back to verify counts and summary statistics, and the config resolver matched the stored hash.

Source: [complete audit and provenance at revision 0aa6b7c](https://github.com/charliekempf/piPokemonRed/blob/0aa6b7c9a749875f1f6fe02abbb6f1001e268351/docs/parcel_cuda.md#completed-run-handoff-audited-2026-09-02). The raw `.bin`, JSON summary, and rendered histograms are local ignored artifacts, not downloadable wiki attachments.

## What projected digits mean

For this configuration:

```text
expected digits = stride commands × digits per token / movement-token probability
                = stride commands × 2 / 0.8
                = stride commands × 2.5
```

Thus, 1,000 simulated movement commands project to 2,500 source digits on this model. The simulation did not consume those digits from pi. Fractional projections and interpolated percentiles are valid statistical summaries even though a real run consumes whole tokens.

The native model also projects time from configuration timing. Explicit battles and menus are missing, so those projections do not validate a real-game ETA. Changing an inflation factor cannot, by itself, establish model fidelity.

## Median, half-life, and hazard

The empirical first-passage half-life is the median: half the audited trials had succeeded by approximately 109,094,020 expected digits. An exponential distribution fitted to the mean would have half-life `mean × ln(2)`, approximately 108,749,334.07 digits.

Those values are close, which is consistent with an approximately exponential shape. It is not a goodness-of-fit test or proof that every input has an independent, identical chance of winning. Position and history matter.

Likewise, `ln(2) / median` is an approximate aggregate hazard per projected digit under that interpretation. It is not the chance of success on a tile, and it cannot be relabeled as a per-command or per-press probability without changing units.

## Censoring and occupancy are different questions

A censored trial reached the chosen horizon without observed success. It may succeed later; counting it as a success at the horizon or dropping it silently biases a completion-time estimate. The zero-censored audited run avoids that particular truncation problem for its reported sample, but it does not prove there are no longer tails beyond the observed trials.

A success histogram contributes one outcome per trial. A progression occupancy histogram contributes observations throughout each trajectory, so longer trials receive more weight. Neither should be presented as the other. [Parcel CUDA Model](Parcel-CUDA-Model) explains the exported formats, and [Measuring Game Progress](Measuring-Game-Progress) covers canonical archive filters.

## What would justify a stronger conclusion?

Stronger claims need representative canonical PyBoy comparisons, objective-specific calibration, explicit treatment of battles/menus and resets, and a stated validation interval. Throughput or a visually plausible histogram is insufficient. For now, the project records an interesting deterministic game trajectory and a useful but simplified statistical model.
