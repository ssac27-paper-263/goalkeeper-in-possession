# The Goalkeeper in Possession
## Visible Optionality, Retention Risk, and Asymmetric Turnover Cost

**MIT Sloan Sports Analytics Conference 2027 — Soccer — Paper ID 263**

Minimal anonymous research repository supporting the SSAC27 full-paper submission.

## Research question

Goalkeeper distribution is usually evaluated after the pass is played, but the decision begins earlier: **what viable options were available before commitment, how risky was the chosen solution, and what did failure expose?**

The paper is organized as:

**OPTIONALITY → RISK → CONSEQUENCE**

- **Visible optionality** is the measurable pre-action decision state.
- **Expected Retention for Goalkeepers (xR-GK)** is the empirical risk layer: the pre-action probability of retaining controlled possession.
- **Expected Threat for Goalkeepers (xT-GK)** is the consequence/value layer: a two-branch framework that prices retained and lost outcomes. The paper does **not** claim that fine-grained xT-GK is a superior universal goalkeeper-ranking metric.

## Headline findings

- **Visible optionality and choice.** In StatsBomb 360 data, direct play was observed on 85.9% (World Cup 2022) and 91.9% (Euro 2024) of distributions with no clear short exit, versus 27.2% and 25.8% with two or more clear exits.
- **Visible optionality and retention.** Adding lane-clear short-option count and a visible central short exit to the event-only control improved match-held-out AUC from 0.6485 to 0.6991 (ΔAUC +0.0506; 95% paired match-cluster CI +0.0348 to +0.0660).
- **Environment dependence.** xR-GK retained moderate discrimination in entirely unseen competitions (AUC 0.645–0.710), while the absolute probability scale shifted by environment.
- **Asymmetric failure cost.** Independently refit cohort models produced a complete lost-branch burden of approximately 2.40–2.90× the value of the possession state surrendered.
- **Target-aware geometry.** Intended-target geometry substantially improved retention discrimination in the target-identifiable sample, but intended-target observation is outcome-selective. This is supporting evidence, not an unbiased all-action target-ranking model.
- **Falsification.** Fine-grained xT-GK did not clearly outperform xR-GK in downstream criterion validation; xR-GK remains the empirical risk component and xT-GK the consequence framework.

The StatsBomb 360 choice relationships are observational and are **not** interpreted as causal pressing effects.

## Repository contents

### `data/`
Minimal source-identification and held-out evidence package:
- exact event-study match manifests and pinned StatsBomb Open Data revision;
- exact StatsBomb 360 source manifest with official URLs, hashes, file sizes, validation status, and pinned upstream commit;
- match-held-out 360 model predictions and paired match-cluster bootstrap draws supporting the primary incremental-retention result.

Raw third-party provider JSON is **not** redistributed here. Exact source files are identified by the included manifests and source metadata.

### `results/`
Human-readable publication evidence supporting the event-only, target-aware, visible-option, portability, falsification, and failure-cost results reported in Paper ID 263.

### `verify_headline_results.py`
Dependency-free verification of the headline numerical claims in the frozen publication evidence.

Run:

```bash
python3 verify_headline_results.py
```

Expected output begins:

```text
MINIMAL SLOAN REPO VERIFICATION: PASS
```

See **[REPRODUCE_FINAL.md](REPRODUCE_FINAL.md)** for verification scope and the data-provenance boundary.

## Data source and attribution

<p align="left">
  <img src="assets/statsbomb-logo.png" alt="StatsBomb" width="220">
</p>

This research uses **StatsBomb Open Data**, including event-linked StatsBomb 360 freeze frames.

Official provider repository: https://github.com/hudl/open-data

StatsBomb's Open Data terms request that published research using the data state StatsBomb as the source and use the official logo. The logo file in `assets/` is the same official logo embedded in the blind manuscript.

The event-data cohorts are pinned to the upstream revision recorded in `data/event/source_info.json`. The 360 source files are identified individually in `data/360/source_manifest.csv`.

StatsBomb's provider terms apply to the underlying third-party data. The MIT license in this repository applies only to original project code.

## Scope and blind-review status

This repository intentionally contains only material needed to support **SSAC27 Paper ID 263** and verify its headline numerical results. It contains no author biography, personal branding, development history, obsolete manuscript versions, coaching-product artifacts, or exploratory research-control files.

The repository URL and public content are intentionally identified by **Paper ID 263**, not by author name, for the SSAC27 blind-review stage.
