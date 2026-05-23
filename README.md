# HelixAccel

> A query planner for biology. Give it a single-cell dataset and an objective (cheapest / fastest / balanced); HelixAccel picks the optimal hardware (CPU, T4, A10G, A100, H100) for every step of the scRNA-seq pipeline, runs it, and logs the outcome. Every run sharpens the planner.

**Status:** MVP in progress. Public benchmarks drop with launch.

## Why

Single-cell pipelines burn money. A naive GPU run can cost more than a tuned CPU run on small datasets; a CPU run on a 1M-cell dataset can take a day. The right machine for each step depends on the shape of the data — and nobody picks it manually.

HelixAccel does. It profiles your count matrix, predicts runtime / cost / memory per hardware tier, and routes each step to the cheapest tier that still hits the biological-quality bar.

## Pipeline

Standard scRNA-seq, twelve steps:

```
load → QC → normalize → log → HVG → scale → PCA → batch integration → KNN → Leiden → UMAP → marker detection
```

Three comparison modes are benchmarked head-to-head:

- **Scanpy on CPU** — baseline
- **RAPIDS-singlecell naive GPU** — single-GPU default
- **HelixAccel routed plan** — per-step hardware selection

## Datasets

- 10k PBMC (10x Genomics, single donor)
- 68k PBMC (10x Genomics, single donor)
- 1.3M E18 mouse brain (10x Genomics)

## Validation gates

A plan is **valid** only if all five quality checks pass:

| Check | Pass |
|---|---|
| ARI vs Scanpy CPU (PBMC) | ≥ 0.90 |
| ARI vs Scanpy CPU (1.3M brain) | ≥ 0.85 |
| Marker overlap (top 20) | ≥ 80% |
| Batch mixing (iLISI) | within 10–15% of CPU reference |
| Cluster count drift | ±1–2 clusters |

Headline metric: **lowest cost per valid result.** Not just lowest cost, not just fastest.

## Benchmarks

Coming with the MVP launch. Watch this repo or join the waitlist below.

## Waitlist & early access

[helixaccel.com/waitlist](https://helixaccel.com/waitlist) — 30 seconds. Tick the pilot box for a free benchmark on your data.

Say hi in [Discussions](https://github.com/HelixAccel/helixaccel/discussions) — tell us about your pipeline, your bottleneck, what you'd want benchmarked first.

## License

TBD before MVP launch.
