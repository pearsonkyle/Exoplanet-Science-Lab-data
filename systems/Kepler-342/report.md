# Kepler-342

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63293562 | 10 | 30 min, 10 min, 2 min | 86,821 | 2458683 to 2460559 |
| Kepler | kplr009892816 | 19 | 29 min, 59 s | 289,780 | 2454965 to 2456391 |

## Kepler-342 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| Kepler | 82 | folded (SNR 35.1) | — | 0.01486 +0.00027 −0.00027 | 87.96 +0.16 −0.15 | 0.720 +0.027 −0.031 | 20.20 +0.88 −0.75 | 4.100 +0.052 −0.059 | 221 +8 −8 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455678.66746 ± 0.00349, P 15.1702010 ± 0.000128 d, 194 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-342 b folded, Kepler](figures/Kepler-342_b_kepler_fold.svg)

## Kepler-342 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.41) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 18.2) | — | 0.01541 +0.00074 −0.00074 | 88.22 +0.08 −0.09 | 0.910 +0.011 −0.012 | 29.26 +1.13 −1.12 | 3.082 +0.146 −0.132 | 237 +23 −22 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 51 transits folded at one period: T0 2455683.33149 ± 0.00241, P 26.2346042 ± 0.000154 d, 157 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-342 c folded, Kepler](figures/Kepler-342_c_kepler_fold.svg)

## Kepler-342 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.75) | — | — | — | — | — | — | — | not run |
| Kepler | 30 | folded (SNR 22.2) | — | 0.01220 +0.00035 −0.00032 | 89.62 +0.25 −0.24 | 0.257 +0.149 −0.166 | 38.37 +1.25 −1.20 | 7.654 +0.245 −0.330 | 149 +9 −8 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455679.70985 ± 0.00643, P 39.4571870 ± 0.000616 d, 149 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-342 d folded, Kepler](figures/Kepler-342_d_kepler_fold.svg)

## Kepler-342 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 155 | not recovered (fold SNR 3.52) | — | — | — | — | — | — | — | not run |
| Kepler | 742 | folded (SNR 18.8) | — | 0.00634 +0.00026 −0.00024 | 87.83 +1.46 −1.77 | 0.173 +0.133 −0.117 | 4.54 +0.12 −0.14 | 2.744 +0.078 −0.067 | 40 +3 −3 | ok, 362 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 787 transits folded at one period: T0 2455678.34434 ± 0.00242, P 1.6442273 ± 0.00000964 d, 40.4 ppm in the fold.

Kepler fit: 362 of 724 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-342 e folded, Kepler](figures/Kepler-342_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-342 b, Kepler-342 c, Kepler-342 d, Kepler-342 e subtracted; 86,358 points over 1875.84 d, white noise 5343 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.47174 d | 14610 | 8.65 | 13.98 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 91.54247 d | 10340 | 3.14 | 9.409 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 84.57272 d | 7375 | 4.78 | 8.833 | 3 | alias (inconsistent depths: χ²/dof 19.3; odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (5800 and 16872 ppm): an eclipsing binary at 169.1454 d?) |
| 89.22932 d | 5686 | 6.18 | 8.743 | 4 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 25.6) |
| 95.84395 d | 10500 | 2.23 | 8.514 | 2 | alias (single event: one transit carries 83% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-342 b, Kepler-342 c, Kepler-342 d, Kepler-342 e subtracted; 288,917 points over 1426.42 d, white noise 114.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.84355 d | 70.07 | 8.63 | 7.735 | 14 | threshold |
| 34.52271 d | 31.9 | 10.5 | 6.29 | 37 | candidate (one transit deviates (epoch 21, 2.7σ; another planet's transit or a gap's edge?)) |
| 13.68124 d | 47.71 | 1.77 | 6.281 | 88 | alias |
| 39.49063 d | 35.73 | 9.27 | 6.026 | 30 | residue |
| 0.6370979 d | 19.93 | 0.387 | 5.702 | 254 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

