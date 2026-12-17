# Kepler-754

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138036531 | 4 | 2 min | 73,450 | 2460313 to 2460559 |
| Kepler | kplr002584163 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-754 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.25) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | folded (SNR 10.7) | — | 0.01476 +0.00071 −0.00075 | 87.74 +0.46 −0.39 | 0.619 +0.067 −0.094 | 15.74 +1.12 −1.01 | 5.670 +0.279 −0.207 | 218 +22 −22 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 100 transits folded at one period: T0 2455696.94316 ± 0.00546, P 14.5600052 ± 0.000189 d, 184 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-754 b folded, Kepler](figures/Kepler-754_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-754 b subtracted; 73,101 points over 246.345 d, white noise 38040 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.14. Listed: 40.69106 d (24060 ppm, SNR 7.053, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.69106 d | 24060 | 1.86 | 7.053 | 3 | candidate |
| 13.57567 d | 17790 | 1.06 | 5.726 | 6 | unstable |
| 14.07595 d | 10150 | 2.63 | 5.586 | 7 | unstable |
| 13.30209 d | 18190 | 0.678 | 5.48 | 8 | candidate |
| 11.52796 d | 12470 | 1.28 | 5.417 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-754 b subtracted; 64,603 points over 1459.41 d, white noise 507.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.53002 d | 302.3 | 0.638 | 6.492 | 0 |  (0 transits with data) |
| 5.764941 d | 197.5 | 0.676 | 6.261 | 0 |  (0 transits with data) |
| 3.526811 d | 214.4 | 0.305 | 5.939 | 0 |  (0 transits with data) |
| 26.69236 d | 218.9 | 2.09 | 5.694 | 50 | candidate |
| 11.29379 d | 176 | 1.17 | 5.419 | 46 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

