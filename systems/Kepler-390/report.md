# Kepler-390

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137340986 | 9 | 30 min, 10 min, 2 min | 88,869 | 2458683 to 2460559 |
| Kepler | kplr005959719 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-390 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 1.35) | — | — | — | — | — | — | — | not run |
| Kepler | 200 | folded (SNR 11.4) | — | 0.00815 +0.00048 −0.00044 | 88.70 +0.61 −0.48 | 0.393 +0.142 −0.179 | 17.49 +0.58 −0.56 | 2.729 +0.139 −0.178 | 66 +8 −7 | ok, 150 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 216 transits folded at one period: T0 2455694.04560 ± 0.00221, P 6.7380979 ± 0.0000381 d, 71.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-390 b folded, Kepler](figures/Kepler-390_b_kepler_fold.svg)

## Kepler-390 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 1.63) | — | — | — | — | — | — | — | not run |
| Kepler | 103 | folded (SNR 10) | — | 0.00908 +0.00062 −0.00063 | 88.90 +0.49 −0.29 | 0.515 +0.136 −0.221 | 27.10 +0.97 −0.93 | 3.196 +0.318 −0.353 | 83 +12 −11 | ok, 100 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 111 transits folded at one period: T0 2455695.64194 ± 0.00277, P 13.0601796 ± 0.0000858 d, 82.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-390 c folded, Kepler](figures/Kepler-390_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-390 b, Kepler-390 c subtracted; 88,448 points over 1875.84 d, white noise 7036 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.35798 d | 11490 | 1.16 | 6.93 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 63.41088 d | 6046 | 1.77 | 6.546 | 4 | candidate |
| 90.68222 d | 9821 | 1.26 | 6.424 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 66.24882 d | 8315 | 1.37 | 6.311 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 97.18156 d | 6723 | 1.62 | 6.244 | 3 | alias (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-390 b, Kepler-390 c subtracted; 64,599 points over 1459.45 d, white noise 173.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.206024 d | 38.89 | 0.664 | 5.687 | 0 |  (0 transits with data) |
| 5.412693 d | 62.54 | 0.617 | 5.67 | 0 |  (0 transits with data) |
| 6.390242 d | 68.55 | 0.602 | 5.643 | 0 |  (0 transits with data) |
| 6.628822 d | 59.61 | 0.778 | 5.456 | 0 |  (0 transits with data) |
| 4.695641 d | 50.33 | 0.698 | 5.303 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

