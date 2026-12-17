# Kepler-461

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63206513 | 9 | 30 min, 10 min, 2 min | 69,307 | 2458683 to 2460533 |
| Kepler | kplr009527334 | 22 | 29 min, 59 s | 479,403 | 2454965 to 2456424 |

## Kepler-461 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 4.66) | — | — | — | — | — | — | — | not run |
| Kepler | 140 | 127 | 7.89 | 0.02977 +0.00034 −0.00033 | 86.49 +0.19 −0.17 | 0.803 +0.015 −0.018 | 13.12 +0.47 −0.40 | 3.129 +0.037 −0.030 | 886 +21 −19 | ok, 127 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.66; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 127 times over 4.0 yr; T0 2455649.152919 ± 0.000676, P 8.31379090 ± 1.4e-5 d; χ²ᵣ 3.347, scatter 34.34 min (median error 7.89 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -4571 ± 2390 ms/yr (ΔBIC -7.434).

![O − C of Kepler-461 b](figures/Kepler-461_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-461 b folded, Kepler](figures/Kepler-461_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-461 b subtracted; 68,905 points over 1849.77 d, white noise 5166 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.59762 d | 76360 | 0.526 | 18.81 | 0 | threshold (0 transits with data) |
| 51.55371 d | 72930 | 0.395 | 18.63 | 0 |  (0 transits with data) |
| 92.42339 d | 89060 | 0.429 | 18.44 | 0 | alias (0 transits with data) |
| 61.61559 d | 89060 | 0.429 | 18.44 | 0 | alias (0 transits with data) |
| 82.03439 d | 47430 | 0.254 | 15.71 | 0 |  (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-461 b subtracted; 478,191 points over 1459.45 d, white noise 140.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.9. Listed: 95.64942 d (476.2 ppm, SNR 15.34, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.44999 d | 773 | 2.4 | 20.24 | 12 | residue (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 86.9; odd/even depths differ by 9.3σ; odd/even depths differ by 9.5σ (1176 and 448 ppm): an eclipsing binary at 182.9000 d?; secondary eclipse at phase 0.818, 68% of the transit's depth (SNR 13.7): a companion that bright is a star (eclipsing binary)) |
| 41.56857 d | 476.8 | 2.27 | 18.73 | 28 | residue (inconsistent depths: χ²/dof 73.9; secondary eclipse at phase 0.600, 63% of the transit's depth (SNR 12.5): a companion that bright is a star (eclipsing binary)) |
| 16.62736 d | 276.4 | 1.73 | 16.43 | 72 | residue (inconsistent depths: χ²/dof 45.6; odd/even depths differ by 5.2σ; odd/even depths differ by 4.5σ (358 and 208 ppm): an eclipsing binary at 33.2547 d?; odd/even transits offset by 17.7 min (3.1σ): an eccentric eclipsing binary at 33.2547 d?) |
| 8.313838 d | 186.8 | 1.99 | 16.31 | 145 | residue (inconsistent depths: χ²/dof 38.6; odd/even depths differ by 5.9σ; odd/even depths differ by 6.1σ (255 and 116 ppm): an eclipsing binary at 16.6277 d?) |
| 95.64942 d | 476.2 | 4.4 | 15.34 | 13 | threshold (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 45.2; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (595 and 387 ppm): an eclipsing binary at 191.2988 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

