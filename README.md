# Substantia Nigra Neuromelanin MRI Pipeline

Neuromelanin MRI lets you visualize the substantia nigra (SN) noninvasively —
no contrast agent, no surgery. The signal comes from the iron-melanin complex
that accumulates in dopaminergic neurons over a lifetime. In Parkinson's
disease, those neurons are the ones dying, which makes neuromelanin MRI a
promising window into dopaminergic integrity across the lifespan. But that
window is only useful if the image processing is tight enough to trust.

This repository contains the pipeline I use to build subject-space SN masks
from neuromelanin-sensitive TSE images, extract quantitative signal metrics,
and iteratively improve mask placement against manual expert tracings. It is
research-pipeline code, built to run reproducibly across a large cohort rather
than as a general-purpose toolbox.

## Alignment examples

| Before correction | After correction |
|---|---|
| ![SN group mask and manual tracing before correction](docs/img/sn_before_correction.png) | ![SN group mask and manual tracing after correction](docs/img/sn_after_correction.png) |

*SN group mask compared with the manual tracing before and after correction.*

![SN localization error and manually identified tissue recovered before and after correction](docs/img/sn_alignment_statistics.png)

*Localization error decreases from 3.53 mm to 0.84 mm; manually identified tissue recovered increases from 68.2% to 89.7%.*

---

## The Problem This Solves

The SN sits in the midbrain, is roughly the size of a small grape, and varies
in position and shape across subjects because of normal differences in brain
geometry, neuromelanin content, and age-related signal change. Getting a
group-level atlas mask to land accurately in each subject's native image space
— without a manual tracing for every single person — is the central challenge
this code addresses.

---

## What This Repository Contains

The pipeline has two parts that address both sides of the same problem.

**`ogrady_black_ant_refresh/` — Mask building and metric extraction**

Warps a probabilistic SN atlas into each subject's native TSE space, builds
binary and probabilistic masks, and extracts neuromelanin intensity and
contrast-to-noise ratio (CNR) metrics for downstream analysis. This is the
production side of the pipeline — getting outputs to exist reliably.

**`pym_sn_kw_alignment/` — Geometry-guided alignment improvement**

Takes subjects where manual KW tracings exist, scores current mask placement
against those tracings using centroid distance and Dice overlap, then runs a
staged native-space rescue to iteratively reduce the error. This is the
quality-improvement side — making sure the outputs are anatomically correct,
not just present.

---

## Requirements

- **ANTs** (2.4+) — deformable registration
- **AFNI** — affine transforms and image arithmetic
- **FSL** — supplementary mask operations
- **Python 3.8+** — `numpy`, `nibabel`, `scipy`, `pandas`
- **MATLAB R2020a+** — neuromelanin metric extraction
- **R** with `rmarkdown`, `lme4`, `ggplot2` — downstream analysis and reporting
- A neuromelanin-sensitive TSE image and T1-weighted MPRAGE per subject
- A probabilistic SN atlas in MNI152 space (see note below)

**Atlas note:** The internal probabilistic atlas is not redistributed here.
The pipeline expects `sn_prob_atlas_mni152.nii.gz` at the path set by
`BLACKANT_ATLAS_ROOT`. A compatible atlas can be built from published SN
atlases in MNI152_2009 space (e.g., Pauli et al. 2018).

---

## Representative Pipeline Entry Points

These scripts are included in this public bundle:

- **Mask generation:** [build_black_ant_masks_v7.sh](ogrady_black_ant_refresh/scripts/build_black_ant_masks_v7.sh)
- **Metric extraction:** [run_irredeemable_black_ant.sh](ogrady_black_ant_refresh/scripts/run_irredeemable_black_ant.sh), which launches [irredeemable_black_ant_V1.m](ogrady_black_ant_refresh/scripts/irredeemable_black_ant_V1.m)
- **Alignment scoring:** [check_sn_alignment_metrics.py](pym_sn_kw_alignment/scripts/check_sn_alignment_metrics.py)
- **Correction and rescue:** [run_raw_kw_correction_loop.sh](pym_sn_kw_alignment/scripts/run_raw_kw_correction_loop.sh)

These are representative entry points into the study workflow. The batch
wrappers retain internal `Scripts/` references and require path configuration,
study inputs, and the relevant MATLAB, imaging-tool, and SLURM dependencies.
They are not a ready-to-run sequence for a fresh checkout.

See the [mask and metric workflow guide](ogrady_black_ant_refresh/README.md)
and [alignment workflow guide](pym_sn_kw_alignment/README.md) for each stage's
role and dependencies.

---

## Pipeline Stages

### Stage 1 — Warp prerequisites

Before any masks are built, the pipeline verifies that each subject has a
template-to-TSE warp chain and an anat-to-TSE affine. Missing warps are rebuilt
via `supervillan_wallet.sh`; missing affines via `unlikable_superhero.sh`. This
prevents silent failures downstream where a mask lands in the wrong place
because a stale or missing transform was silently reused.

### Stage 2 — Subject-space mask generation

`build_black_ant_masks_v*.sh` warps the probabilistic SN atlas through the
subject-specific warp chain into native TSE space. It thresholds at a
configurable probability cutoff and writes binary and probabilistic masks
alongside control-region masks — putamen, brainstem, dorsal cochlear nucleus —
needed for CNR estimation.

### Stage 3 — Neuromelanin metric extraction

`irredeemable_black_ant_v*.m` reads the subject-space masks and computes
intensity ratios, CNR, and occupancy metrics for the SN, control regions, and
brainstem. Outputs are per-subject rows that merge into a cohort-level table
for statistical analysis.

### Stage 4 — Alignment scoring and rescue *(active development)*

For subjects where manual KW tracings are available,
`check_sn_alignment_metrics.py` scores current mask placement using Dice
overlap and centroid distance. The rescue pipeline in `pym_sn_kw_alignment/`
then runs staged correction:

1. **Scalar translation sweep** — applies a gain ladder to the KW-vs-pre
   centroid delta and accepts the best stage per subject
2. **Per-axis micro-gain rescue** — tests signed per-axis gains independently
   for subjects that did not improve under the scalar sweep
3. **Residual refinement** — targeted follow-up on remaining high-delta
   subjects using a finer local search

Progress across the 108-subject KW-tracing cohort:

| Stage | Subjects improved |
|---|---|
| Scalar translation sweep | 67 / 108 |
| Per-axis gain rescue | 41 / 41 remaining |
| Residual refinement | in progress |

The next step is extending this approach to subjects without manual tracings
using an anchor-geometry offset model trained on the KW-known cohort.

---

## Downstream Analysis

Once the masks and metrics are staged, `Thunderbolts_v*.Rmd` runs mixed-effects
models of neuromelanin signal against age, cardiovascular, and autonomic
variables.

### Example study results

![Whole-SN contrast-to-noise ratio in control and Parkinson's disease groups](docs/img/sn_whole_nucleus_results.png)

*Whole-SN contrast-to-noise ratio (CNR) by group. The analysis shown reports
lower CNR in the Parkinson's disease (PD) group after adjustment for age, sex,
and education.*

![Nigrosome N1 and N2 contrast-to-noise ratios in control and Parkinson's disease groups](docs/img/sn_nigrosome_results.png)

*Nigrosome N1 and N2 CNR by group. Both comparisons are reported as significant
after adjustment in the analysis shown.*

These figures illustrate downstream study analyses. The clinical source data
and the exact analysis inputs used for these figures are not included in this
public script bundle.

---

## Scientific Context

This pipeline supports the SNHEART study, a lifespan neuroimaging study of
cardiac and autonomic function. The SN is one of two target nuclei — the locus
coeruleus (LC) is the other — chosen because both carry neuromelanin signal and
both are implicated in early autonomic and dopaminergic dysfunction in
Parkinson's disease.

---

## Repository Layout

```
ogrady_black_ant_refresh/     Mask building and neuromelanin metric extraction
  scripts/                    Shell, Python, and MATLAB scripts
  README.md                   Full workflow guide

pym_sn_kw_alignment/          Native-space SN-to-KW alignment and rescue
  scripts/                    Alignment scoring and rescue scripts
  README.md                   Full workflow guide
```

---

## Development History

This repository reflects the working pipeline, updated as the research
progresses. The alignment rescue work in `pym_sn_kw_alignment/` is actively
evolving. Commit history tracks real development decisions, not a
post-hoc cleanup.

---

## Reproducibility Notes

Path conventions follow the internal study structure and will need adjustment
for external use. Subject lists and atlas files are not redistributed.
Adapting the pipeline to a new dataset means updating path and environment
configuration; the logic of each stage is documented in the per-module READMEs.
