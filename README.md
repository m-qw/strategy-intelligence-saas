# Strategy Intelligence Engine

**An AI-assisted quantitative research platform designed to determine which trading strategy archetype is best suited to a given market environment — built around statistically validated research methodology rather than signal generation.**

> This is a portfolio showcase. Source code is private due to ongoing research and intellectual property considerations. Technical walkthroughs and demonstrations are available on request.

---

## The problem this project addresses

Most retail trading systems ask *"which strategy makes the most money?"* — a question that invites overfitting, because backtests can always be tuned to look profitable in hindsight.

This project asks a different, harder question instead:

> **When does a given strategy's edge hold, and when does it break down?**

The goal is a *Performance Protection Layer*: a system that understands the conditions under which a strategy archetype (trend-following, momentum, breakout, mean-reversion, range, swing) is likely to succeed or fail — rather than a black-box signal generator.

---

## Research methodology

Every strategy candidate is pushed through a validation pipeline built around one governing rule: **a good backtest result is treated as a bug until proven otherwise.**

- **Archetype specification** — each strategy family is defined as a frozen, falsifiable behavioral spec before any code is written, closing off ambiguities that would otherwise let a result be rationalized after the fact.
- **Causality auditing** — every signal is verified against deliberately corrupted future data to guarantee zero lookahead bias.
- **Parameter robustness testing** — strategies are evaluated across a small, pre-committed parameter grid to distinguish a genuine performance *plateau* from an overfit *island* (a single lucky setting surrounded by failure).
- **Walk-forward validation** — strategies are replayed across multiple pre-committed, non-overlapping historical periods with zero re-optimization, to test survival across different market regimes.
- **Monte Carlo stress testing** — trade sequences are perturbed via order-shuffling and bootstrap resampling to separate genuine statistical edge from path-dependent luck or a small number of outlier trades.
- **Multiple-testing bias correction** — every parameter and configuration tested across the pipeline is logged, so that final results can be corrected for selection bias rather than reported at face value.

Multiple strategy archetypes were evaluated through the complete validation pipeline. Several produced attractive historical results but failed robustness or walk-forward validation, demonstrating the importance of statistical validation over raw backtest performance. That asymmetry — some archetypes survive rigorous testing, most don't, and survival is often asset-specific — is itself a core research finding, feeding directly into the next phase: mapping *which market environment* predicts *which archetype* will hold.

---

## Skills demonstrated

`Python` · `Quantitative Research Design` · `Statistical Validation` · `Time-Series Backtesting` · `Monte Carlo Simulation` · `Overfitting Prevention` · `Research Pipeline Architecture` · `pandas / numpy`

---

## Status

Archetype discovery and validation (robustness, walk-forward, Monte Carlo) are complete for a working candidate. Current work focuses on statistical validation and market environment classification.

---

*Interested in the technical details, code walkthrough, or full research log? Feel free to reach out.*
