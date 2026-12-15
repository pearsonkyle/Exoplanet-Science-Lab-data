# Kepler-172

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237157751 | 7 | 2 min | 122,049 | 2459391 to 2460533 |
| Kepler | kplr006422155 | 16 | 29 min, 59 s | 260,001 | 2454965 to 2456391 |

## Kepler-172 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | not recovered (fold SNR 4.1) | — | — | — | — | — | — | — | not run |
| Kepler | 325 | folded (SNR 45.1) | — | 0.01926 +0.00091 −0.00057 | 87.29 +1.77 −2.11 | 0.374 +0.210 −0.236 | 7.86 +0.52 −0.92 | 2.717 +0.054 −0.063 | 371 +36 −21 | ok, 303 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 352 transits folded at one period: T0 2455679.17435 ± 0.00225, P 2.9403077 ± 0.0000161 d, 397 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-172 b folded, Kepler](figures/Kepler-172_b_kepler_fold.svg)

## Kepler-172 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 151 | folded (SNR 39.4) | — | 0.02121 +0.00091 −0.00059 | 88.20 +1.14 −1.25 | 0.427 +0.199 −0.257 | 13.59 +1.15 −1.88 | 3.349 +0.047 −0.047 | 450 +39 −24 | ok, 150 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 165 transits folded at one period: T0 2455679.31973 ± 0.00286, P 6.3889806 ± 0.0000444 d, 446 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-172 c folded, Kepler](figures/Kepler-172_c_kepler_fold.svg)

## Kepler-172 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.59) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 19.1) | — | 0.01868 +0.00115 −0.00093 | 88.65 +0.74 −0.67 | 0.598 +0.153 −0.278 | 25.59 +4.61 −4.41 | 3.589 +0.135 −0.109 | 349 +44 −34 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455671.33768 ± 0.00307, P 14.6271012 ± 0.000109 d, 309 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-172 d folded, Kepler](figures/Kepler-172_d_kepler_fold.svg)

## Kepler-172 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 17.6) | — | 0.02320 +0.00153 −0.00133 | 89.00 +0.28 −0.31 | 0.789 +0.074 −0.115 | 45.10 +8.79 −7.55 | 3.870 +0.134 −0.109 | 538 +73 −60 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 33 transits folded at one period: T0 2455687.48590 ± 0.00285, P 35.1181731 ± 0.000243 d, 451 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-172 e folded, Kepler](figures/Kepler-172_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-172 b, Kepler-172 c, Kepler-172 d, Kepler-172 e subtracted; 121,512 points over 1142.48 d, white noise 15770 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.78874 d | 4359 | 3.37 | 6.483 | 7 | candidate |
| 51.1569 d | 5671 | 3.1 | 6.37 | 5 | candidate |
| 78.75301 d | 7175 | 2.63 | 6.176 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 0.8771788 d | 1478 | 0.917 | 6.043 | 194 | candidate |
| 60.58507 d | 5298 | 4.72 | 6.042 | 3 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-172 b, Kepler-172 c, Kepler-172 d, Kepler-172 e subtracted; 259,284 points over 1426.41 d, white noise 304.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.98303 d | 273.7 | 3.22 | 6.378 | 10 | candidate |
| 74.06429 d | 515.7 | 0.637 | 6.336 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 8, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ) |
| 35.65599 d | 252 | 1.31 | 5.831 | 10 | residue (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 16, 9.6σ; another planet's transit or a gap's edge?)) |
| 72.84906 d | 203.4 | 2.82 | 5.356 | 14 | candidate |
| 21.39972 d | 173.9 | 1.15 | 5.183 | 20 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

