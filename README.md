# NeuroKURO

**Circadian Phase Reconstruction Engine v1.0**

NeuroKURO reconstructs an individual's circadian phase from their sleep
schedule, with sub-20-minute MAE on public datasets and **without any
wearable hardware**. It returns a continuous circadian time (CT) value,
a labelled phase window, an alertness curve over the next 24 hours, and
a graded confidence score.

It is the engine behind the **biological circuit-breaker** in KURO's
trading systems and the substrate for downstream pharmacological-timing
APIs.

---

## Validation

| Dataset | N | MAE | Notes |
|---------|---|-----|-------|
| **MMASH** | 20  | **0.29 h** (≈17 min) | Multilevel Monitoring of Activity and Sleep in Healthy people |
| **SANDD** | 368 | **0.31 h** (≈19 min) | Sleep and Naps Daytime Dataset |

Both numbers are independently reproducible from the harness in this
repository's documentation. Methodology and per-subject error
distributions are described in [VALIDATION.md](VALIDATION.md).

---

## Provenance

- **Author / PI:** Henry George Lowe-Sevilla
- **ORCID:** [0009-0006-4864-9740](https://orcid.org/0009-0006-4864-9740)
- **Preprint (Zenodo DOI):** [zenodo.org/records/18869320](https://zenodo.org/records/18869320)
- **Manuscript (under review):** *Journal of Sleep Research*, submission ref **JSR-03-26-0011**
- **Patent:** IP Australia provisional, filed **2 April 2026**
- **Affiliation:** KURO Technologies (ABN 45 340 322 909), Da Nang, Vietnam

---

## What the engine does

Given a sleep schedule (onset, wake time, timezone, optional
chronotype source), NeuroKURO returns:

```
{
  "phase": {
    "ct": 6.3,
    "ct_label": "CT6-8 Cortisol peak window",
    "local_time_anchor": "14:20",
    "confidence": 0.81,
    "confidence_breakdown": {
      "consistency_score": 0.85,
      "data_density": "high",
      "variance_score": 0.42
    },
    "source": "oura"
  },
  "next_transition": {
    "ct": 8.0,
    "description": "Mid-morning peak transitioning to afternoon plateau",
    "local_time": "16:20"
  },
  "curve": [
    { "hour": 0,  "ct":  0.0, "alertness_index": 0.12, "label": "Trough" },
    { "hour": 14, "ct":  6.3, "alertness_index": 0.91, "label": "Peak"   }
  ],
  "metadata": {
    "timezone": "Asia/Ho_Chi_Minh",
    "model_version": "1.0",
    "computed_at": "2026-04-18T07:20:00Z"
  }
}
```

See [examples/](examples/) for full input and output specimens.

---

## The reference dashboard

NeuroKURO ships with a reference web surface — a glass-material dashboard
that consumes the engine's output directly. It is the canonical example
of how to render a phase estimate to a non-technical user.

The conversational layer ("KURO-1") presents each model response in three
visually distinct slots: the **verdict** (one short anchor sentence with
the named phase, alertness number, and time-to-next-transition), the
**implication** (one body sentence on what the phase means in practice),
and the **constraint** (one advisory line on what to avoid). The four
biological phases — *Rising / Peak / Winding Down / Overnight Repair* —
render inline as Pokédex-style type pills carrying each phase's
circadian colour signature; tapping a pill opens a classification panel
with the window, biological state paragraph, stat bars, and the next
predicted transition.

Substantive claims in the constraint slot can be expanded via a "Show
explanation" toggle that pulls a three-bullet RAG-backed substantiation
panel from the chronopharmacology layer, ending with a source-basis
footer (`MAE 0.31h, N=368`). The interface is honest about being a
reconstruction; nothing is hidden behind a wellness gloss.

The dashboard's atmospheric tint shifts with the user's current phase —
amber in the rising window, blue at peak, periwinkle in the wind-down,
indigo overnight. The aesthetic is taxonomic precision (Sugimori),
clinical honesty as design language (Ripps), and an alchemical
temperament line per phase (Mercury / Gold / Silver / Lead).

---

## Why it exists

Circadian phase is the most under-instrumented variable in human
biology. Wearables can estimate it with bespoke spectral hardware, but
there is a population-scale opportunity to derive a useful estimate
from sleep alone, which is universally observable, ethically clean,
and already self-reported by every fitness app, phone, and smart bed.

NeuroKURO closes that gap with an MAE under 20 minutes on validated
public datasets. That is good enough to:

- **Schedule pharmacology** (chronotherapy windows for stimulants,
  hypnotics, glucocorticoids, and chemotherapy timing).
- **Operate as a risk gate** in trading systems, refusing entries that
  would coincide with a known executive-function trough.
- **Drive consumer applications** that surface alertness, timing
  windows, and a personalised CT clock.

---

## License

**MIT.** See [LICENSE](LICENSE).

NeuroKURO is the open-source heart of the KURO portfolio. The
surrounding deployment infrastructure (KURO OS, KURO::PAY) is
proprietary; the science is not.

---

## Contact

henry@kuroglass.net
