# Kepler-308

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005289854 | 13 | 29 min | 50,190 | 2455003 to 2456424 |

## Kepler-308 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 106 | folded (SNR 15.6) | — | 0.02148 +0.00119 −0.00088 | 88.53 +0.85 −1.09 | 0.586 +0.194 −0.294 | 22.57 +4.00 −5.06 | 2.756 +0.079 −0.055 | 461 +53 −37 | ok, 102 windows |

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455713.49326 ± 0.00243, P 9.6949883 ± 0.0000573 d, 416 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-308 b folded, Kepler](figures/Kepler-308_b_kepler_fold.svg)

## Kepler-308 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 68 | folded (SNR 14.9) | — | 0.02161 +0.00168 −0.00114 | 88.79 +0.80 −1.13 | 0.533 +0.245 −0.325 | 25.50 +3.69 −6.52 | 4.059 +0.126 −0.156 | 467 +75 −48 | ok, 66 windows |

Kepler: too shallow to time transit by transit; all 78 transits folded at one period: T0 2455710.44010 ± 0.00351, P 15.3823551 ± 0.000132 d, 419 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-308 c folded, Kepler](figures/Kepler-308_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-308 b, Kepler-308 c subtracted; 50,016 points over 1421.19 d, white noise 588.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.539849 d | 214.6 | 0.23 | 5.77 | 0 |  (0 transits with data) |
| 4.117725 d | 115.8 | 2.04 | 5.763 | 253 | candidate |
| 13.43196 d | 250.5 | 1.23 | 5.453 | 36 | candidate |
| 5.201402 d | 224.2 | 0.533 | 5.03 | 0 |  (0 transits with data) |
| 6.909445 d | 196.8 | 0.91 | 4.995 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

