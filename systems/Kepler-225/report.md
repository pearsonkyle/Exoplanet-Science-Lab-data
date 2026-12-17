# Kepler-225

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63203294 | 1 | 2 min | 18,136 | 2460533 to 2460559 |
| Kepler | kplr010340423 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-225 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 1.93) | — | — | — | — | — | — | — | not run |
| Kepler | 199 | folded (SNR 20.3) | — | 0.02148 +0.00071 −0.00080 | 88.59 +0.55 −0.39 | 0.418 +0.101 −0.154 | 17.00 +0.71 −0.66 | 2.829 +0.095 −0.119 | 461 +31 −34 | ok, 194 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 216 transits folded at one period: T0 2455696.08917 ± 0.00224, P 6.7389354 ± 0.0000359 d, 463 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-225 b folded, Kepler](figures/Kepler-225_b_kepler_fold.svg)

## Kepler-225 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 73 | folded (SNR 35) | — | 0.03601 +0.00081 −0.00078 | 88.84 +0.12 −0.11 | 0.670 +0.037 −0.046 | 33.21 +1.38 −1.37 | 3.424 +0.070 −0.079 | 1297 +59 −56 | ok, 72 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 78 transits folded at one period: T0 2455687.38405 ± 0.00269, P 18.7941201 ± 0.00012 d, 1200 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-225 c folded, Kepler](figures/Kepler-225_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-225 b, Kepler-225 c subtracted; 18,057 points over 25.8108 d, white noise 32970 ppm; periods 0.5 to 12.905 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5095191 d | 16840 | 0.104 | 5.64 | 50 | candidate |
| 0.637062 d | 17010 | 0.131 | 5.556 | 38 | candidate |
| 0.689715 d | 8849 | 0.46 | 5.297 | 36 | candidate |
| 2.173453 d | 20960 | 0.246 | 5.069 | 11 | candidate |
| 3.044435 d | 16780 | 0.501 | 4.974 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-225 b, Kepler-225 c subtracted; 64,625 points over 1459.45 d, white noise 638.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.014467 d | 298.1 | 0.462 | 5.844 | 0 |  (0 transits with data) |
| 1.320999 d | 187.3 | 0.245 | 5.716 | 0 |  (0 transits with data) |
| 5.413305 d | 220.8 | 0.659 | 5.538 | 0 |  (0 transits with data) |
| 1.773272 d | 189.9 | 0.29 | 5.438 | 0 |  (0 transits with data) |
| 1.713383 d | 170.5 | 0.338 | 5.398 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

