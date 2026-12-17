# Kepler-446

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123417850 | 8 | 30 min, 2 min, 3 min | 114,295 | 2459010 to 2460533 |
| Kepler | kplr008733898 | 7 | 29 min, 59 s | 59,403 | 2455463 to 2456424 |

## Kepler-446 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 105 | not recovered (fold SNR 4.02) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | folded (SNR 41.6) | — | 0.05037 +0.00298 −0.00260 | 88.21 +1.13 −1.19 | 0.450 +0.203 −0.267 | 14.58 +1.48 −2.13 | 0.780 +0.035 −0.037 | 2537 +309 −255 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 314 transits folded at one period: T0 2455944.29531 ± 0.000721, P 1.5654123 ± 0.00000407 d, 2210 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-446 b folded, Kepler](figures/Kepler-446_b_kepler_fold.svg)

## Kepler-446 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 64 | not recovered (fold SNR 4.11) | — | — | — | — | — | — | — | not run |
| Kepler | 146 | folded (SNR 21.8) | — | 0.04229 +0.00361 −0.00404 | 88.85 +0.80 −0.78 | 0.459 +0.210 −0.305 | 22.52 +3.12 −3.18 | 0.945 +0.083 −0.071 | 1789 +319 −325 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 164 transits folded at one period: T0 2455944.72200 ± 0.000796, P 3.0362019 ± 0.00000872 d, 1520 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-446 c folded, Kepler](figures/Kepler-446_c_kepler_fold.svg)

## Kepler-446 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | folded (SNR 22) | — | 0.04932 +0.00588 −0.00566 | 88.70 +0.54 −0.43 | 0.758 +0.102 −0.222 | 33.39 +7.52 −5.87 | 0.856 +0.100 −0.083 | 2432 +615 −526 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 98 transits folded at one period: T0 2455944.61498 ± 0.000821, P 5.1488913 ± 0.0000152 d, 2000 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-446 d folded, Kepler](figures/Kepler-446_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-446 b, Kepler-446 c, Kepler-446 d subtracted; 113,862 points over 1522.79 d, white noise 35130 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 7.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.30809 d | 9642 | 6.01 | 6.438 | 5 | candidate |
| 63.97562 d | 14520 | 3.32 | 6.334 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 10.71006 d | 16420 | 0.432 | 6.109 | 17 | candidate |
| 44.19935 d | 9394 | 5.49 | 5.925 | 4 | candidate (single event: one transit carries 66% of the SNR²) |
| 5.628726 d | 13290 | 0.321 | 5.604 | 30 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-446 b, Kepler-446 c, Kepler-446 d subtracted; 59,171 points over 960.776 d, white noise 987.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.16943 d | 9176 | 0.239 | 13.94 | 0 | threshold (0 transits with data) |
| 73.628 d | 8974 | 0.29 | 13.88 | 0 | alias (0 transits with data) |
| 96.62795 d | 3833 | 0.818 | 9.273 | 0 | threshold (0 transits with data) |
| 90.56288 d | 7418 | 0.397 | 9.168 | 0 | threshold (0 transits with data) |
| 58.90529 d | 2456 | 0.9 | 8.055 | 1 | alias (1 transit with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

