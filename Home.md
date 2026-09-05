# Pi Plays Pokémon

This experiment asks what happens when a fixed stream of pi digits supplies every Game Boy input in Pokémon Red. PyBoy runs the game, checkpoints preserve its state, and a local reviewer makes the resulting trajectory inspectable.

The input generator is deliberately blind. It does not see battles, menus, positions, or objectives when choosing a button. Observing progress is an analysis task, not a source of control decisions.

## Choose a starting point

| What you want to do | Start here |
| --- | --- |
| Run the project for the first time | [Getting Started](Getting-Started) |
| Set up a free Oracle server from scratch | [Oracle Always Free Setup](Oracle-Cloud-Operations) |
| Understand the experiment | [How Pi Controls Pokémon](How-Pi-Controls-Pokemon) |
| Extend or resume an existing trajectory | [Running and Resuming Experiments](Running-and-Resuming-Experiments) |
| Watch and inspect a checkpoint | [Using the Web Reviewer](Using-the-Web-Reviewer) |
| Understand the charts | [Measuring Game Progress](Measuring-Game-Progress) |
| Run the optional GPU estimator | [Parcel CUDA Model](Parcel-CUDA-Model) |
| Interpret the published findings | [Results and Interpretation](Results-and-Interpretation) |
| Understand implementation and benchmark choices | [Architecture and Performance](Architecture-and-Performance) |
| Diagnose a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |

## Two kinds of evidence

**Canonical gameplay:** Super Stride is the default mode. The September 1, 2026 audit records **130,200 digits** for the default `super_stride` run; the **largest audited digit count is 196,000,000** in `statistical_walk`, using PyBoy 2.7.0. Changing the default does not add a new gameplay audit. A digit count measures input replay, not completion of the game. The tracked [current project state](https://github.com/charliekempf/piPokemonRed/blob/main/docs/current_state.md) is the authority for published progress.

**Statistical estimation:** the September 2, 2026 CUDA audit records 100,000 completed Super Stride trials in a simplified Oak's Parcel model. Those trajectories use a seeded random generator and produce expected digit projections. They do not replay the canonical pi run or establish a real-game completion time.

Keep these two result types separate when comparing charts or discussing success. [Results and Interpretation](Results-and-Interpretation) explains the units and assumptions.

## What you need locally

The main workflow needs Python, the pinned project dependencies, a legally obtained local ROM, and a local plain-text pi digit file. CUDA is optional. The repository contains source and documentation; it does not distribute ROMs, digit streams, savestates, or generated gameplay media.

## How this wiki is maintained

This wiki explains the project and provides practical workflows. Tracked configuration, source code, architectural decisions, and audited records remain authoritative. Each technical page links to its sources so settings can be checked against the current implementation.

Start with the [repository README](https://github.com/charliekempf/piPokemonRed/blob/main/README.md) for a compact overview, or use the [documentation index](https://github.com/charliekempf/piPokemonRed/blob/main/docs/README.md) for component references.
