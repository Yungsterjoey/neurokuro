# NeuroKURO — Architecture

NeuroKURO v1.0 is a single-file, deterministic phase-reconstruction
model. It has no learned weights and no opaque tensors; every output is
traceable back to a small set of biologically-motivated transforms
applied to sleep timing. This document describes the model in prose.

---

## 1. The estimand

We are estimating **circadian time (CT)**: an internal phase variable,
in hours, where CT0 is the body's subjective biological midnight and
CT12 is the subjective biological midday. The published reference
points (DLMO, cortisol peak, body-temperature minimum) sit at well-
characterised positions on this clock.

CT is *not* clock time. The whole point of the model is to map clock
time onto biological time for a given individual.

---

## 2. The inputs

The model accepts a small, robust set of features:

- **Sleep onset** (clock time, with timezone).
- **Wake time** (clock time, with timezone).
- **Timezone** (IANA string).
- **Optional age** (used to correct the chronotype prior).
- **Optional source tag** (Oura ring / Apple Health / manual entry).

Everything else is derived.

---

## 3. The pipeline

### 3.1 MSF — mid-sleep on free days

The first transform is the **mid-sleep function** (MSF). This is a
chronotype proxy used widely in chronobiology: the midpoint of the
sleep episode on days unconstrained by social schedules. The MSF
literature provides age-corrected normative distributions; we use
those directly.

MSF is the *anchor*. It sets where this subject's biological midnight
sits in clock time, on average.

### 3.2 Gain-weighted phase correction

A naive MSF anchor over-fits to single-night noise: a late bedtime on
one night should not shift the inferred phase by an equivalent amount
the next morning. NeuroKURO applies a **gain-weighted correction** in
which:

- Each new sleep observation contributes to the phase estimate with a
  *gain* proportional to its **consistency** with the subject's
  recent history.
- High-variance sleep schedules suppress their own influence: the
  gain falls as the variance grows, so the model becomes
  conservative when the data is noisy.
- A **chronotype prior** (age-corrected MSF distribution) acts as a
  bayesian regulariser when data density is low.

The result is a CT estimate that is biologically interpretable, robust
to single-night outliers, and gracefully degrades when input quality
falls.

### 3.3 Confidence breakdown

Every phase estimate ships with a structured confidence object:

- **`consistency_score`** — how steady this subject's recent sleep
  schedule has been. Higher is better.
- **`data_density`** — `high` / `medium` / `manual`, reflecting both
  the amount of input data and its provenance.
- **`variance_score`** — a normalised standard deviation of recent
  sleep midpoints. High variance is a warning that this estimate
  should be treated as a soft prior, not a hard reading.

Downstream consumers (e.g. the trading-system circuit breaker) read
this object and can refuse to act on a low-confidence estimate.

### 3.4 Curve generation

Given an anchored CT and a fixed circadian curve template (canonical
alertness profile across the 24-hour cycle), the model produces a
24-element curve indexed by clock hour, with an `alertness_index` and
a label per hour.

The template itself is a literature-derived alertness shape; the
*positioning* of the curve in clock time is what NeuroKURO is doing.

---

## 4. What NeuroKURO is not

- **Not a wearable.** It does not measure light, temperature, HRV, or
  movement. It only consumes sleep timing.
- **Not a learned model.** There is no training loop, no checkpoint,
  no opaque inference. The "weights" are biologically-motivated
  constants that map directly onto chronobiology literature.
- **Not a medical device.** Outputs describe biological *timing*,
  not clinical state. No diagnostic claim is implied or supported.
- **Not a chronotype questionnaire.** Chronotype enters as a *prior*
  via the age-corrected MSF distribution. Subjects do not self-report
  morningness/eveningness scores into this engine.

---

## 5. Why it works

The biology is on the model's side. Mid-sleep on free days is a
remarkably stable proxy for an individual's underlying phase: it
correlates strongly with DLMO under controlled conditions, and the
correlation survives the move to free-living data. The novelty here
is not the existence of that correlation — it is the *gain-weighted
correction*, which lets the engine produce sub-20-minute MAE estimates
on free-living populations where naive mid-sleep models score in the
30–60 minute range.

The headline numbers are recorded in [VALIDATION.md](VALIDATION.md).
