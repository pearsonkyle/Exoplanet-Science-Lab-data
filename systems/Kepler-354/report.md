# Kepler-354

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120578185 | 6 | 2 min | 104,741 | 2459391 to 2460533 |
| Kepler | kplr006026438 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-354 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 4.46) | — | — | — | — | — | — | — | not run |
| Kepler | 189 | folded (SNR 27.6) | — | 0.02157 +0.00050 −0.00047 | 89.59 +0.29 −0.38 | 0.120 +0.109 −0.084 | 16.51 +0.35 −0.37 | 2.561 +0.045 −0.046 | 465 +22 −20 | ok, 177 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 208 transits folded at one period: T0 2455675.19308 ± 0.00217, P 5.4766819 ± 0.0000289 d, 492 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-354 b folded, Kepler](figures/Kepler-354_b_kepler_fold.svg)

## Kepler-354 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.61) | — | — | — | — | — | — | — | not run |
| Kepler | 62 | folded (SNR 9.82) | — | 0.01628 +0.00119 −0.00108 | 89.33 +0.37 −0.28 | 0.424 +0.166 −0.235 | 36.15 +1.35 −1.18 | 3.292 +0.246 −0.313 | 265 +40 −34 | ok, 60 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 70 transits folded at one period: T0 2455681.50445 ± 0.00279, P 16.9350444 ± 0.000115 d, 300 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-354 c folded, Kepler](figures/Kepler-354_c_kepler_fold.svg)

## Kepler-354 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 44 | folded (SNR 10.1) | — | 0.01739 +0.00091 −0.00094 | 89.71 +0.19 −0.27 | 0.235 +0.220 −0.153 | 45.49 +1.48 −1.46 | 3.991 +0.163 −0.316 | 302 +32 −32 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 49 transits folded at one period: T0 2455676.57589 ± 0.00341, P 24.2097495 ± 0.000201 d, 323 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-354 d folded, Kepler](figures/Kepler-354_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-354 b, Kepler-354 c, Kepler-354 d subtracted; 104,312 points over 1142.48 d, white noise 37860 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.71805 d | 26250 | 1.38 | 6.84 | 3 | residue (single event: one transit carries 56% of the SNR²) |
| 52.18416 d | 20760 | 1.77 | 6.642 | 4 | candidate |
| 49.74187 d | 20210 | 1.92 | 6.413 | 3 | candidate |
| 50.64782 d | 16320 | 2.28 | 6.341 | 4 | candidate |
| 3.983401 d | 9731 | 0.561 | 5.505 | 36 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-354 b, Kepler-354 c, Kepler-354 d subtracted; 50,032 points over 1426.41 d, white noise 477.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.55844 d | 215.4 | 2.45 | 5.836 | 43 | alias |
| 51.01344 d | 319.9 | 2.24 | 5.671 | 20 | candidate |
| 15.72274 d | 208.7 | 1.28 | 5.08 | 38 | unstable |
| 12.40653 d | 171.3 | 1.28 | 4.514 | 47 | candidate |
| 21.83327 d | 166.5 | 2.14 | 4.454 | 50 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

