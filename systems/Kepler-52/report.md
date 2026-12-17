# Kepler-52

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399825554 | 10 | 2 min | 163,289 | 2459391 to 2460559 |
| Kepler | kplr011754553 | 23 | 29 min, 59 s | 707,833 | 2454965 to 2456424 |

## Kepler-52 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.66) | — | — | — | — | — | — | — | not run |
| Kepler | 111 | folded (SNR 39.6) | — | 0.03108 +0.00086 −0.00085 | 88.44 +0.24 −0.24 | 0.594 +0.055 −0.069 | 21.78 +0.98 −1.14 | 2.337 +0.050 −0.053 | 966 +54 −52 | ok, not converged, 98 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455694.71032 ± 0.00181, P 7.8774605 ± 0.0000339 d, 955 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-52 b folded, Kepler](figures/Kepler-52_b_kepler_fold.svg)

## Kepler-52 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 29.2) | — | 0.02964 +0.00071 −0.00080 | 89.11 +0.16 −0.15 | 0.557 +0.064 −0.078 | 35.95 +1.77 −1.77 | 3.022 +0.055 −0.066 | 878 +42 −47 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 59 transits folded at one period: T0 2455693.89335 ± 0.00258, P 16.3848431 ± 0.0001 d, 789 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-52 c folded, Kepler](figures/Kepler-52_c_kepler_fold.svg)

## Kepler-52 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 20.4) | — | 0.02730 +0.00079 −0.00079 | 89.48 +0.09 −0.09 | 0.556 +0.064 −0.073 | 61.58 +3.10 −3.09 | 3.900 +0.083 −0.076 | 745 +44 −43 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 31 transits folded at one period: T0 2455677.06008 ± 0.00341, P 36.4453096 ± 0.000295 d, 712 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-52 d folded, Kepler](figures/Kepler-52_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-52 b, Kepler-52 c, Kepler-52 d subtracted; 162,469 points over 1168.55 d, white noise 16370 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.55102 d | 7935 | 5.32 | 7.432 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 80.32584 d | 5831 | 5.8 | 6.679 | 3 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 5, -2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ) |
| 68.66046 d | 5295 | 4.5 | 6.581 | 4 | candidate (single event: one transit carries 63% of the SNR²) |
| 54.8344 d | 10400 | 1.17 | 6.575 | 4 | alias |
| 83.13935 d | 6696 | 5.27 | 6.559 | 2 | alias (single event: one transit carries 81% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-52 b, Kepler-52 c, Kepler-52 d subtracted; 706,138 points over 1459.46 d, white noise 2057 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.06617 d | 636.4 | 0.882 | 6.173 | 9 | candidate |
| 45.62935 d | 458.6 | 1.27 | 5.855 | 14 | unstable (single event: one transit carries 60% of the SNR²) |
| 11.94302 d | 131.2 | 3.13 | 5.759 | 74 | alias (inconsistent depths: χ²/dof 2.0) |
| 23.65345 d | 130.1 | 5.55 | 5.743 | 39 | residue (inconsistent depths: χ²/dof 3.1) |
| 67.96188 d | 216.2 | 6.07 | 5.724 | 13 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 5, 5.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

