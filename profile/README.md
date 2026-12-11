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

## License & Citation (Dual Agreement)

Harmonized derivatives retain the licensing terms and attribution requirements of their contributing source cohorts (see per-release metadata and `participants.tsv`). Users must cite the original source cohorts.

All datasets and derivatives in this collection are distributed under a **Dual Agreement** — users must fulfill **both** agreements, and where terms differ, the **more restrictive** agreement governs:

- **Original Dataset Agreement:** Underlying data remain subject to each source dataset's original license or Data Use Agreement (including original author/consortium citation and any commercial vs. non-commercial or controlled-access restrictions).
- **Fiber Data Hub Derivative Agreement:** DSI Studio processed and harmonized derivatives (`.sz`, `.gqi.fz`, `.qsdr.fz`, `.dz`, QC tables) are licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** (https://creativecommons.org/licenses/by-sa/4.0/), requiring citation of Yeh, FC (2025), *DSI Studio: an integrated tractography platform and fiber data hub for accelerating brain research*, *Nature Methods* (https://doi.org/10.1038/s41592-025-02762-8), and acknowledgment of ACCESS allocation `CIS200026` (Boerner et al., *PEARC '23*, https://doi.org/10.1145/3569951.3597559).
