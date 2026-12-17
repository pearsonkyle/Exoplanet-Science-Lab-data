# Kepler-353

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239229234 | 6 | 10 min, 3 min, 2 min | 66,780 | 2459770 to 2460559 |
| Kepler | kplr006382217 | 17 | 29 min, 59 s | 162,448 | 2454965 to 2456391 |

## Kepler-353 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 208 | folded (SNR 12.5) | — | 0.01703 +0.00119 −0.00116 | 88.41 +0.85 −0.49 | 0.488 +0.132 −0.259 | 17.45 +0.72 −0.72 | 2.237 +0.254 −0.162 | 290 +42 −38 | ok, 91 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 228 transits folded at one period: T0 2455676.80676 ± 0.00176, P 5.7952740 ± 0.0000247 d, 269 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-353 b folded, Kepler](figures/Kepler-353_b_kepler_fold.svg)

## Kepler-353 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.22) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 23.5) | — | 0.02516 +0.00087 −0.00086 | 88.53 +0.25 −0.23 | 0.574 +0.066 −0.080 | 22.32 +0.99 −0.88 | 2.434 +0.123 −0.089 | 633 +44 −43 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.22; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 158 transits folded at one period: T0 2455681.73417 ± 0.002, P 8.4110123 ± 0.0000409 d, 563 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-353 c folded, Kepler](figures/Kepler-353_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-353 b, Kepler-353 c subtracted; 66,512 points over 789.319 d, white noise 30170 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.55135 d | 40020 | 1.08 | 7.141 | 4 | alias |
| 74.54673 d | 61670 | 0.99 | 7.023 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 12.70549 d | 16990 | 1.27 | 5.783 | 13 | alias |
| 17.77694 d | 26200 | 0.718 | 5.743 | 9 | candidate (single event: one transit carries 55% of the SNR²) |
| 8.505746 d | 20070 | 0.571 | 5.477 | 18 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-353 b, Kepler-353 c subtracted; 161,933 points over 1426.42 d, white noise 556.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.18622 d | 249.2 | 2.49 | 5.739 | 42 | alias |
| 6.040809 d | 141.7 | 1.6 | 5.69 | 190 | unstable |
| 3.377626 d | 147.9 | 0.772 | 5.66 | 21 | alias |
| 2.629233 d | 207.4 | 0.293 | 5.537 | 27 | alias |
| 1.822996 d | 144.8 | 0.414 | 5.496 | 40 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

