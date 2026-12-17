# Kepler-730

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 352013543 | 6 | 2 min | 100,386 | 2459391 to 2460559 |
| Kepler | kplr009141746 | 15 | 29 min | 59,060 | 2455003 to 2456424 |

## Kepler-730 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 5.39) | — | — | — | — | — | — | — | not run |
| Kepler | 189 | 188 | 2.09 | 0.08140 +0.00060 −0.00070 | 86.54 +0.26 −0.24 | 0.614 +0.027 −0.031 | 10.17 +0.27 −0.24 | 4.355 +0.022 −0.023 | 6627 +98 −114 | ok, 188 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.39; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 188 times over 3.9 yr; T0 2455754.177087 ± 0.000119, P 6.49168082 ± 1.9e-6 d; χ²ᵣ 1.229, scatter 2.403 min (median error 2.09 min). No flag.

No period stands out in the O − C.

Period change (not significant): 357.2 ± 318 ms/yr (ΔBIC 3.682).

![O − C of Kepler-730 b](figures/Kepler-730_b_oc.svg)

**Velocities:** no velocities.

![Kepler-730 b folded, Kepler](figures/Kepler-730_b_kepler_fold.svg)

## Kepler-730 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 50 | not recovered (fold SNR 3.8) | — | — | — | — | — | — | — | not run |
| Kepler | 433 | folded (SNR 7.85) | — | 0.00898 +0.00086 −0.00068 | 86.31 +2.47 −2.47 | 0.383 +0.273 −0.254 | 6.01 +0.40 −0.38 | 3.419 +0.273 −0.657 | 81 +16 −12 | ok, 416 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 460 transits folded at one period: T0 2455712.34254 ± 0.00346, P 2.8518834 ± 0.0000241 d, 85.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-730 c folded, Kepler](figures/Kepler-730_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-730 b, Kepler-730 c subtracted; 100,003 points over 1168.55 d, white noise 43300 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.65593 d | 21930 | 4.57 | 9.642 | 5 | alias (one transit deviates (epoch 14, -5.1σ; another planet's transit or a gap's edge?)) |
| 25.82442 d | 24630 | 3.44 | 9.034 | 5 | candidate (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 11.3) |
| 99.50489 d | 28140 | 5.43 | 8.513 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 10.32935 d | 11110 | 3.98 | 7.586 | 13 | candidate (inconsistent depths: χ²/dof 8.3) |
| 16.75971 d | 20560 | 2.15 | 7.241 | 6 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 68, 5.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-730 b, Kepler-730 c subtracted; 58,886 points over 1421.2 d, white noise 453 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.57536 d | 301.5 | 2.52 | 5.963 | 20 | candidate |
| 2.504627 d | 65.03 | 1.32 | 4.55 | 333 | candidate |
| 1.674425 d | 79.54 | 0.59 | 4.527 | 0 |  (0 transits with data) |
| 0.7619484 d | 59.52 | 0.468 | 4.467 | 0 |  (0 transits with data) |
| 1.12573 d | 58.57 | 0.658 | 4.282 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

