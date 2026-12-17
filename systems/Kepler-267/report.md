# Kepler-267

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269357457 | 9 | 2 min, 3 min | 153,612 | 2459420 to 2460584 |
| Kepler | kplr010166274 | 21 | 29 min, 59 s | 524,820 | 2454965 to 2456424 |

## Kepler-267 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 69 | not recovered (fold SNR 3) | — | — | — | — | — | — | — | not run |
| Kepler | 293 | folded (SNR 45.4) | — | 0.03475 +0.00079 −0.00082 | 87.70 +0.32 −0.30 | 0.572 +0.050 −0.066 | 14.25 +0.55 −0.59 | 1.553 +0.037 −0.029 | 1208 +56 −57 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 313 transits folded at one period: T0 2455695.63045 ± 0.00136, P 3.3537315 ± 0.0000108 d, 1070 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-267 b folded, Kepler](figures/Kepler-267_b_kepler_fold.svg)

## Kepler-267 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 1.6) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 38.3) | — | 0.04389 +0.00133 −0.00128 | 87.85 +0.13 −0.11 | 0.859 +0.015 −0.017 | 22.96 +1.01 −0.82 | 1.356 +0.036 −0.036 | 1927 +118 −111 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 156 transits folded at one period: T0 2455694.09441 ± 0.00111, P 6.8774421 ± 0.0000181 d, 1430 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-267 c folded, Kepler](figures/Kepler-267_c_kepler_fold.svg)

## Kepler-267 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | folded (SNR 24.7) | — | 0.03849 +0.00105 −0.00095 | 89.35 +0.07 −0.06 | 0.671 +0.034 −0.041 | 59.36 +2.48 −2.24 | 2.900 +0.062 −0.058 | 1482 +82 −72 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 42 transits folded at one period: T0 2455702.65443 ± 0.00226, P 28.4647660 ± 0.000153 d, 1340 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-267 d folded, Kepler](figures/Kepler-267_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-267 b, Kepler-267 c, Kepler-267 d subtracted; 152,982 points over 1164.34 d, white noise 29270 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.70308 d | 2907 | 4.11 | 7.484 | 63 | unstable |
| 52.87502 d | 11990 | 2.48 | 6.754 | 6 | candidate |
| 26.43759 d | 8523 | 2.46 | 5.788 | 8 | alias (odd/even depths differ by 3.8σ; odd/even depths differ by 3.6σ (960 and 12399 ppm): an eclipsing binary at 52.8752 d?) |
| 1.520352 d | 1988 | 2.37 | 5.614 | 150 | candidate |
| 3.040657 d | 4394 | 0.884 | 5.291 | 74 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-267 b, Kepler-267 c, Kepler-267 d subtracted; 523,567 points over 1459.46 d, white noise 681.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.76554 d | 545.9 | 1.38 | 6.405 | 21 | candidate |
| 80.6146 d | 527.8 | 2.67 | 5.801 | 11 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 13, 4.3σ; another planet's transit or a gap's edge?)) |
| 77.1757 d | 524 | 2.43 | 5.66 | 13 | alias |
| 74.26201 d | 428.4 | 2.82 | 5.353 | 15 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 14, 8.4σ; another planet's transit or a gap's edge?)) |
| 10.99142 d | 166.7 | 2.56 | 5.099 | 91 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

