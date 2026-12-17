# Kepler-382

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268612521 | 4 | 2 min | 70,640 | 2460313 to 2460559 |
| Kepler | kplr009364290 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-382 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.46) | — | — | — | — | — | — | — | not run |
| Kepler | 255 | folded (SNR 16.8) | — | 0.01309 +0.00043 −0.00052 | 87.15 +0.55 −0.42 | 0.546 +0.059 −0.086 | 10.96 +0.50 −0.44 | 3.122 +0.120 −0.061 | 171 +12 −13 | ok, 252 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 275 transits folded at one period: T0 2455695.55219 ± 0.0028, P 5.2621032 ± 0.000035 d, 154 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-382 b folded, Kepler](figures/Kepler-382_b_kepler_fold.svg)

## Kepler-382 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |
| Kepler | 107 | folded (SNR 13.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455700.29145 ± 0.0017, P 12.1628368 ± 0.0000491 d, 248 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-382 b, Kepler-382 c subtracted; 70,301 points over 246.344 d, white noise 20030 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.624315 d | 6908 | 1.08 | 6.041 | 12 | candidate |
| 4.774781 d | 3978 | 1.57 | 5.481 | 20 | candidate |
| 5.917845 d | 5104 | 1.03 | 5.431 | 19 | candidate |
| 1.117483 d | 2466 | 0.894 | 5.367 | 88 | candidate |
| 3.572419 d | 4067 | 0.95 | 5.247 | 29 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-382 b, Kepler-382 c subtracted; 64,600 points over 1459.45 d, white noise 331.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5381102 d | 68.03 | 0.182 | 5.511 | 0 |  (0 transits with data) |
| 1.243703 d | 56.7 | 0.599 | 5.502 | 0 |  (0 transits with data) |
| 13.03683 d | 79.3 | 3.18 | 5.466 | 103 | unstable |
| 1.926712 d | 71.04 | 0.58 | 5.403 | 0 |  (0 transits with data) |
| 2.160257 d | 57.76 | 0.876 | 5.162 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

