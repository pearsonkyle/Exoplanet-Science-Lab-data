# Kepler-288

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004455231 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-288 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 188 | folded (SNR 14.4) | — | 0.01327 +0.00052 −0.00046 | 88.88 +0.75 −0.81 | 0.260 +0.174 −0.172 | 13.27 +0.58 −0.57 | 3.396 +0.151 −0.136 | 176 +14 −12 | ok, 184 windows |

Kepler: too shallow to time transit by transit; all 201 transits folded at one period: T0 2455802.90183 ± 0.00279, P 6.0975591 ± 0.0000477 d, 174 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-288 b folded, Kepler](figures/Kepler-288_b_kepler_fold.svg)

## Kepler-288 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 61 | folded (SNR 30.9) | — | 0.02502 +0.00049 −0.00054 | 88.79 +0.19 −0.16 | 0.605 +0.053 −0.066 | 28.65 +1.65 −1.36 | 4.262 +0.060 −0.066 | 626 +25 −27 | ok, 61 windows |

Kepler: too shallow to time transit by transit; all 65 transits folded at one period: T0 2455804.67027 ± 0.00364, P 19.3057274 ± 0.000196 d, 571 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-288 c folded, Kepler](figures/Kepler-288_c_kepler_fold.svg)

## Kepler-288 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 21 | folded (SNR 15.6) | — | 0.02189 +0.00077 −0.00080 | 89.44 +0.10 −0.08 | 0.582 +0.057 −0.080 | 59.32 +3.10 −2.73 | 6.087 +0.282 −0.122 | 479 +34 −34 | ok, 21 windows |

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455818.08585 ± 0.00537, P 56.6376002 ± 0.000851 d, 417 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-288 d folded, Kepler](figures/Kepler-288_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-288 b, Kepler-288 c, Kepler-288 d subtracted; 54,775 points over 1238.54 d, white noise 373.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.30089 d | 183.9 | 1.89 | 6.008 | 49 | candidate |
| 4.11917 d | 137.9 | 0.522 | 5.617 | 0 |  (0 transits with data) |
| 3.104286 d | 91.08 | 0.833 | 5.377 | 0 |  (0 transits with data) |
| 3.942159 d | 117.6 | 0.627 | 5.344 | 0 |  (0 transits with data) |
| 3.340303 d | 63.39 | 1.74 | 5.218 | 330 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

