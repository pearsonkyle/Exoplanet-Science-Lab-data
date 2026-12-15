# Kepler-1467

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009031209 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1467 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 26 | 22 | 18 | 0.04045 +0.00094 −0.00081 | 89.86 +0.10 −0.15 | 0.142 +0.149 −0.095 | 57.15 +1.83 −2.14 | 6.438 +0.180 −0.169 | 1636 +77 −65 | ok, 22 windows |

**All missions on one line:** 22 times over 3.5 yr; T0 2455746.965347 ± 0.016400, P 47.05598185 ± 2.1e-3 d; χ²ᵣ 43.3, scatter 120.5 min (median error 18 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 58830 ± 375000 ms/yr (ΔBIC 2.027).

![O − C of Kepler-1467 b](figures/Kepler-1467_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1467 b folded, Kepler](figures/Kepler-1467_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1467 b subtracted; 64,509 points over 1459.45 d, white noise 503.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.181009 d | 96.6 | 17.4 | 13.79 | 437 | threshold (inconsistent depths: χ²/dof 1.9) |
| 6.364613 d | 117.1 | 22 | 13.2 | 217 | threshold (inconsistent depths: χ²/dof 1.8) |
| 77.65066 d | 633.2 | 4.68 | 10.5 | 18 | residue (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 23.5; odd/even depths differ by 6.5σ; odd/even depths differ by 6.4σ (270 and 1035 ppm): an eclipsing binary at 155.3013 d?) |
| 81.89587 d | 642.1 | 4.36 | 10.2 | 17 | residue (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 23.5; odd/even depths differ by 6.7σ; odd/even depths differ by 6.5σ (217 and 1032 ppm): an eclipsing binary at 163.7917 d?) |
| 93.59267 d | 706.5 | 4.19 | 9.728 | 12 | residue (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 33.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

