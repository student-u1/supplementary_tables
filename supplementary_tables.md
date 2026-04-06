# Supplementary Tables for Rebuttal

This page provides additional tables referenced in the rebuttal for TabMamba.

## Table S1. Scan-strategy ablation

This table shows that enabling tri-axis bidirectional Mamba with learnable fusion in all stages is inferior to the proposed low-resolution-only deployment, while also being substantially more expensive.

| Variant | Axis design | Direction | Fusion | Placement | Dice | HD95 | Params | FLOPs | Latency |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| B0 | No Mamba branch | - | - | - | 90.87 | 3.89 | 68.5M | 193.4 | 0.35 s |
| B1 | Single-axis (D only) | uni | - | s={2,3} | 90.79 | 3.96 | 69.8M | 198.6 | 0.36 s |
| B2 | Single-axis (D only) | bi | - | s={2,3} | 90.85 | 3.87 | 69.8M | 206.9 | 0.39 s |
| B3 | Tri-axis independent | uni | equal fusion | s={2,3} | 90.92 | 3.90 | 72.1M | 209.4 | 0.39 s |
| B4 | Tri-axis independent | uni | learnable fusion | s={2,3} | 90.90 | 3.83 | 72.1M | 209.7 | 0.40 s |
| B5 | Tri-axis independent | bi | equal fusion | s={2,3} | 90.95 | 3.80 | 72.8M | 213.8 | 0.40 s |
| B6 | Tri-axis independent | bi | learnable fusion | all stages | 90.81 | 3.94 | 74.0M | 311.2 | 0.60 s |
| B7 | Ours | bi | learnable fusion | s={2,3} | 90.98 | 3.75 | 72.8M | 214.9 | 0.41 s |

**Observation.** The comparison between B6 and B7 is the key result. The proposed low-resolution-only deployment achieves better accuracy and lower cost than the all-stage variant.

## Table S2. Fragmentation and topology analysis on ET

This table evaluates whether the proposed design improves structural continuity on the enhancing tumor region.

| Method | ET #CC | ET ΔCC | ET Largest-CC Ratio | ET Small-Component Ratio | ET Surface Dice |
| --- | ---: | ---: | ---: | ---: | ---: |
| B0 (No Mamba) | 2.31 | 1.24 | 0.781 | 0.136 | 83.12 |
| B4 (Tri-axis + learnable fusion) | 1.74 | 0.98 | 0.848 | 0.084 | 85.01 |
| SegMamba-V2 | 1.88 | 0.92 | 0.833 | 0.097 | 84.34 |
| Ours | 1.47 | 0.71 | 0.889 | 0.058 | 86.46 |

**Observation.** Compared with SegMamba-V2, the proposed method yields fewer connected components, a higher largest-component ratio, a lower small-component ratio, and a better ET Surface Dice.
