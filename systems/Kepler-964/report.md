# Kepler-964

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139155506 | 10 | 30 min, 2 min | 149,765 | 2458683 to 2460559 |
| Kepler | kplr005375194 | 14 | 29 min | 51,814 | 2454965 to 2456424 |

## Kepler-964 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 1.96) | — | — | — | — | — | — | — | not run |
| Kepler | 77 | 70 | 16.2 | 0.02391 +0.00032 −0.00035 | 89.86 +0.10 −0.15 | 0.062 +0.068 −0.043 | 25.98 +0.46 −0.45 | 4.056 +0.069 −0.068 | 571 +16 −17 | ok, 70 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.96; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 70 times over 4.0 yr; T0 2455705.401119 ± 0.003630, P 13.52248419 ± 1.1e-4 d; χ²ᵣ 10.91, scatter 63.68 min (median error 16.2 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -16330 ± 18400 ms/yr (ΔBIC -4.353).

![O − C of Kepler-964 b](figures/Kepler-964_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-964 b folded, Kepler](figures/Kepler-964_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-964 b subtracted; 149,194 points over 1875.84 d, white noise 10480 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 49.7. Listed: 86.24273 d (64410 ppm, SNR 35.51, 2 transits); 88.10165 d (61850 ppm, SNR 34.81, 2 transits); 71.15889 d (58440 ppm, SNR 34.6, 2 transits); 96.38886 d (59860 ppm, SNR 33.98, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.66328 d | 110300 | 0.65 | 46.04 | 1 | threshold (1 transit with data) |
| 86.24273 d | 64410 | 0.65 | 35.51 | 2 | threshold |
| 88.10165 d | 61850 | 0.706 | 34.81 | 2 | threshold (odd/even depths differ by 32.3σ (8347 and 123359 ppm): an eclipsing binary at 176.2033 d?) |
| 71.15889 d | 58440 | 0.706 | 34.6 | 2 | threshold (odd/even depths differ by 26.9σ (4058 and 96342 ppm): an eclipsing binary at 142.3178 d?) |
| 81.74015 d | 76550 | 0.751 | 34.42 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-964 b subtracted; 51,598 points over 1459.45 d, white noise 177.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.61396 d | 265 | 7.51 | 14.79 | 13 | residue (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 50.2) |
| 40.51611 d | 169.7 | 9.17 | 14.62 | 26 | residue (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 23.0) |
| 94.44412 d | 327.2 | 5.21 | 13.2 | 10 | threshold (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 60.5) |
| 92.95734 d | 296.1 | 5.13 | 12.21 | 10 | residue (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 57.3; odd/even depths differ by 10.3σ; odd/even depths differ by 10.2σ (93 and 600 ppm): an eclipsing binary at 185.9147 d?) |
| 71.21672 d | 237.7 | 6.05 | 12.18 | 14 | residue (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 41.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

