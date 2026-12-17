# Kepler-54

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271262203 | 8 | 2 min, 10 min | 134,222 | 2459391 to 2460559 |
| Kepler | kplr007455287 | 27 | 29 min, 59 s | 680,360 | 2454965 to 2456424 |

## Kepler-54 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.59) | — | — | — | — | — | — | — | not run |
| Kepler | 157 | folded (SNR 29.7) | — | 0.02532 +0.00064 −0.00061 | 89.72 +0.19 −0.27 | 0.109 +0.102 −0.076 | 22.36 +0.50 −0.56 | 2.777 +0.059 −0.049 | 641 +33 −31 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 169 transits folded at one period: T0 2455692.14099 ± 0.00253, P 8.0108442 ± 0.0000482 d, 670 ppm in the fold.

Kepler fit: 79 of 157 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-54 b folded, Kepler](figures/Kepler-54_b_kepler_fold.svg)

## Kepler-54 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 103 | folded (SNR 13.7) | — | 0.01806 +0.00068 −0.00064 | 89.77 +0.16 −0.22 | 0.118 +0.115 −0.081 | 29.70 +0.97 −1.02 | 3.118 +0.108 −0.091 | 326 +25 −23 | ok, 103 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455688.66824 ± 0.00432, P 12.0713306 ± 0.000124 d, 280 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-54 c folded, Kepler](figures/Kepler-54_c_kepler_fold.svg)

## Kepler-54 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.56) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 13.1) | — | 0.02299 +0.00116 −0.00105 | 89.41 +0.25 −0.17 | 0.491 +0.124 −0.195 | 47.79 +2.17 −2.46 | 3.030 +0.199 −0.250 | 528 +55 −47 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 65 transits folded at one period: T0 2455699.17304 ± 0.00246, P 20.9957958 ± 0.000123 d, 493 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-54 d folded, Kepler](figures/Kepler-54_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-54 b, Kepler-54 c, Kepler-54 d subtracted; 133,748 points over 1168.55 d, white noise 37900 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.43461 d | 32000 | 1.69 | 6.914 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 58.38334 d | 35140 | 1.02 | 6.702 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 80.44546 d | 38060 | 1.56 | 6.641 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 61.53464 d | 38410 | 1.43 | 6.46 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 6.862726 d | 14460 | 0.349 | 5.637 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-54 b, Kepler-54 c, Kepler-54 d subtracted; 678,560 points over 1459.46 d, white noise 668.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.008984 d | 252.2 | 1.94 | 8.819 | 156 | residue (inconsistent depths: χ²/dof 2.2) |
| 12.07797 d | 289.1 | 2.05 | 8.421 | 102 | residue (inconsistent depths: χ²/dof 2.3) |
| 76.86571 d | 1088 | 1.18 | 8.205 | 8 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 13, 13.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 8.0σ (2981 and 500 ppm): an eclipsing binary at 153.7314 d?) |
| 69.56096 d | 955.1 | 0.755 | 7.508 | 7 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 15, 15.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 4.6σ (1694 and 518 ppm): an eclipsing binary at 139.1219 d?) |
| 36.24016 d | 560.4 | 1.36 | 7.462 | 31 | residue (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 28, 12.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

