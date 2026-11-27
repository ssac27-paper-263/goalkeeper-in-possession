# Reproduce / verify the SSAC27 Paper 263 evidence package

This repository is a **frozen evidence and provenance package** for the SSAC27 full-paper submission. It is designed to let a reviewer verify the numerical claims reported in the manuscript without redistributing StatsBomb's raw third-party JSON.

## Fast verification

From the repository root:

```bash
python3 verify_headline_results.py
```

Expected first line:

```text
MINIMAL SLOAN REPO VERIFICATION: PASS
```

The verifier checks:

- all five event-study match manifests total **722 matches**;
- the StatsBomb 360 source manifest contains **348** validated official source files pinned to one upstream commit;
- unseen-competition xR-GK AUC remains within the reported **0.645–0.710** range;
- the pooled visible-option retention comparison remains **0.6485 → 0.6991** with ΔAUC about **+0.0506** and the reported positive confidence interval;
- the camera-visible-area robustness result remains positive;
- direct-play shares by 0 / 1 / 2+ clear short exits match the paper;
- the complete lost-branch burden remains approximately **2.40–2.90×** origin value;
- target-aware geometry and target-selection caveats remain consistent with the publication evidence;
- the raw-to-derived StatsBomb 360 reproduction audit reports no unexplained discrepancies.

## Data provenance

Event-data cohorts are identified by exact match manifests under `data/event/manifests/` and the pinned upstream StatsBomb Open Data revision in `data/event/source_info.json`.

StatsBomb 360 source files are identified individually in `data/360/source_manifest.csv`, including official URL, byte size, HTTP status, SHA256, JSON validity, and pinned upstream commit.

Raw provider JSON is **not** redistributed in this repository.

## What this repository does not claim

This minimal package verifies the frozen publication evidence and provenance. It is not presented as a complete refitting environment for every historical development experiment. The manuscript's primary scientific comparisons are supported by held-out predictions, paired bootstrap draws, publication result tables, source manifests, and the reproduction audit included here.
