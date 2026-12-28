# UNSUP_Cluster_JULE

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation.feature_embedding` |
| Learning paradigm (method) | unsupervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 |
| Verdict | **pass** - converged, NMI above random assignment + 0.05 |
| Metric | NMI = **0.5226** (reference: chance / trivial baseline = 0.0269) |
| Training loss, first 10 % → last 10 % | 1.70872 → 0.71459 |
| Compute | 0.004 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

JULE (Yang et al. 2016) reduced: CNN embedding; every 500 steps agglomerative clustering (Ward, 36) of 3000 crops' embeddings, all crops assigned to the nearest cluster mean; the CNN is trained with a cluster-label CE head + triplet loss (margin 0.2) on those labels. Workshop: no recurrent partial merging; ACC 0.395, 36 clusters used, 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b8.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b8.py --model jule
python - <<'EOF'
import json; print(json.load(open("runs/unsb_jule/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
