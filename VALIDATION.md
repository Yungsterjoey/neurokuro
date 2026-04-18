# NeuroKURO — Validation

This document records the validation methodology, datasets, and results
for **NeuroKURO v1.0**. The numbers in this file are *ground truth*:
they are not edited under any circumstances except by re-running the
validation harness on the same datasets at the same model version.

---

## 1. Datasets

### 1.1 MMASH — Multilevel Monitoring of Activity and Sleep in Healthy people

- **N:** 20 subjects
- **Population:** healthy adult males
- **Acquisition window:** 24 hours per subject
- **Phase reference:** salivary melatonin, dim-light melatonin onset (DLMO)
- **Public:** PhysioNet
- **Why it matters:** clean within-subject reference. Tight, low-noise.

### 1.2 SANDD — Sleep and Naps Daytime Dataset

- **N:** 368 subjects
- **Population:** broader demographic, free-living conditions
- **Acquisition window:** multi-day actigraphy
- **Phase reference:** mid-sleep on free days (MSF), age-corrected
- **Public:** open scientific corpus
- **Why it matters:** scale + free-living conditions. Tests generalisation,
  not laboratory fit.

---

## 2. Method

For each subject:

1. Extract sleep onset, wake time, and timezone from the dataset.
2. Compute the mid-sleep function (MSF) and apply age-correction where
   demographic metadata is available.
3. Run the v1.0 phase reconstruction model to produce a predicted
   circadian time (CT) at the dataset's reference time-of-measurement.
4. Compare predicted CT against the dataset's reference phase (DLMO for
   MMASH, age-corrected MSF for SANDD).
5. Record absolute error in hours; aggregate per-dataset MAE.

The full mathematical derivation underlying the model — the
**gain-weighted phase correction** with chronotype priors — is
described in [ARCHITECTURE.md](ARCHITECTURE.md).

---

## 3. Results

| Dataset | N   | MAE (hours) | MAE (minutes) | Source                          |
|---------|-----|-------------|---------------|---------------------------------|
| MMASH   | 20  | **0.29**    | ≈17 min       | DLMO reference                  |
| SANDD   | 368 | **0.31**    | ≈19 min       | Age-corrected MSF reference     |

These are the headline numbers reported in the Zenodo preprint and the
JSR-03-26-0011 manuscript currently under review.

### 3.1 Comparison to literature

Wearable-only circadian estimators (light sensing, heart rate
variability, skin temperature) report MAEs in the range of 30–60
minutes against DLMO under free-living conditions. NeuroKURO achieves
sub-20-minute MAE *without any hardware*, using only sleep timing.

This is the contribution. It is the entire reason this engine exists.

---

## 4. Scope and limits

- Validated on **healthy adult populations**. Pediatric and shift-work
  populations are out of scope for v1.0.
- Phase outputs are **not medical advice**. They describe biological
  *timing*, not clinical state.
- The model assumes a roughly entrained subject. A subject in active
  jet-lag, shift rotation, or post-sleep-deprivation rebound will
  receive a low-confidence flag in `confidence_breakdown.variance_score`.
- No claim is made about the entrainment effect of light or behavioural
  interventions. Those belong to a downstream protocol layer, not the
  reconstruction engine.

---

## 5. Reproducibility

The validation harness is deterministic given a fixed `model_version`
and dataset hash. Anyone with access to the public MMASH and SANDD
corpora can reproduce the headline numbers above by running the harness
described in `circadian_validation.js` against `circadian_model.js` at
`MODEL_VERSION = "1.0"`.

The implementation itself ships in the canonical NeuroKURO source
distribution (this repository), under the MIT license declared in
[LICENSE](LICENSE).
