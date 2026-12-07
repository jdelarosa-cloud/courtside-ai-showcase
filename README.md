# Courtside AI

**A research system that asks one question carefully: can NBA player-points totals be forecast well enough to beat the prices on a regulated prediction market?**

> The source code is in a private repository. This page describes the project, how it is built, and what it shows. I'm happy to walk through the code in an interview.

## What it does

- **Captures market data** for NBA "player points" contracts at fixed cutoffs before tip-off, on a schedule, and stores each capture as a timestamped evidence bundle.
- **Builds labels from settled markets** and from a licensed statistics feed, keeping track of where every number came from (licensed, scraped, or derived).
- **Fits baseline models** (including interval-censored models for "over/under" style outcomes) and evaluates them out of sample.
- **Runs paper trading only.** Simulated picks are scored against real settlements with fake money. Nothing in the system can place an order.
- **Writes a daily research report** and a small local dashboard.

## How it's built

| Area | Details |
| --- | --- |
| Language | Python |
| Data sources | Prediction-market API, licensed NBA statistics API, public box scores |
| Testing | pytest, about 1,600 test cases |
| Ops | Windows Task Scheduler jobs for unattended daily capture |
| Process | Work broken into numbered packages, each planned, built, and independently reviewed before approval |

## What I focused on

- **Provenance first.** Every stored fact records its source and licence tier, and the model harness refuses data it is not allowed to use.
- **Honest labelling.** Results are marked experimental, retrospective or shadow, and no economic claim is made without evidence that backs it.
- **No look-ahead.** Captures are frozen at their cutoff time, so evaluation cannot leak post-game information.
- **Safety by design.** There is no real-money path. Paper trading is the ceiling.

## Status

Active research project. The capture pipeline, evidence store and evaluation harness work and are tested. Forecasting is still experimental.
