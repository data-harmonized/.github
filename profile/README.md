# Fiber Data Hub — Harmonized 2-Shell MNI Database (`data-harmonized`)

Standardized, cross-cohort harmonized human diffusion MRI databases resampled in 2.0 mm MNI space onto a common 2-shell diffusion acquisition template (`human_2mm_b1000o3_b2000o4.sz`), with consistent subject identifiers (`sub-<cohort><origID>`, Option A convention).

## Repositories

| Repository | Scope |
| --- | --- |
| [`data-harmonized/brain`](https://github.com/data-harmonized/brain) | Age-stratified (5-year bins) healthy human controls with exact age & sex (`human_2mm_b1000o3_b2000o4.sz`, Option A `sub-<cohort><origID>`) |
| [`data-harmonized/disease`](https://github.com/data-harmonized/disease) | Harmonized non-lesion clinical human diffusion MRI cohorts (patients without focal structural lesions) |
| [`data-harmonized/disease2`](https://github.com/data-harmonized/disease2) | Harmonized focal structural lesion clinical human diffusion MRI cohorts (tumor, stroke, resection, epilepsy surgery, MS, TBI) |

## Mirrors & Access

- **Open Storage Network (OSN — Primary):** `https://uma1.osn.mghpcc.org/fiber-data-hub-public/data-harmonized/`
- **GitHub Releases (Mirror):** `https://github.com/data-harmonized`
- **DSI Studio:** Accessible through the Fiber Data Hub interface (`https://brain.labsolver.org`).

## License, Attribution & Citation

Harmonized derivatives retain the licensing terms and attribution requirements of their contributing source cohorts (see per-release metadata and `participants.tsv`). Users must cite the original source cohorts.

When using Fiber Data Hub harmonized databases, please also cite:

- Yeh F-C. *Nature Methods* (2025) — Fiber Data Hub (`https://brain.labsolver.org`).
