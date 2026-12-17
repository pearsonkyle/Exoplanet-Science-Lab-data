# Kepler-291

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158631683 | 2 | 2 min | 31,675 | 2460480 to 2460533 |
| Kepler | kplr006936909 | 18 | 29 min, 59 s | 168,596 | 2454965 to 2456424 |

## Kepler-291 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.58) | — | — | — | — | — | — | — | not run |
| Kepler | 342 | folded (SNR 22.1) | — | 0.02043 +0.00074 −0.00079 | 85.40 +0.84 −0.80 | 0.687 +0.061 −0.089 | 8.53 +0.69 −0.63 | 2.410 +0.099 −0.102 | 417 +31 −32 | ok, 206 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 370 transits folded at one period: T0 2455694.94029 ± 0.00197, P 3.5465139 ± 0.0000166 d, 363 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-291 b folded, Kepler](figures/Kepler-291_b_kepler_fold.svg)

## Kepler-291 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.97) | — | — | — | — | — | — | — | not run |
| Kepler | 219 | folded (SNR 12.2) | — | 0.01648 +0.01098 −0.00531 | 85.73 +2.00 −1.72 | 0.882 +0.330 −0.411 | 11.56 +0.89 −0.76 | 1.928 +1.422 −1.928 | 272 +482 −147 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 231 transits folded at one period: T0 2455695.38376 ± 0.0013, P 5.7007104 ± 0.0000175 d, 310 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-291 c folded, Kepler](figures/Kepler-291_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-291 b, Kepler-291 c subtracted; 31,462 points over 53.2489 d, white noise 196800 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.01527 d | 75940 | 5.01 | 7.203 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 13.63326 d | 174800 | 1.08 | 6.509 | 3 | candidate |
| 4.411416 d | 64470 | 1 | 5.557 | 12 | candidate |
| 0.5879654 d | 36260 | 0.498 | 5.543 | 75 | candidate |
| 2.205768 d | 45580 | 1.11 | 5.5 | 22 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-291 b, Kepler-291 c subtracted; 168,034 points over 1459.46 d, white noise 586.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.950278 d | 139.9 | 2.07 | 5.106 | 131 | alias |
| 1.62311 d | 113.4 | 0.539 | 5.04 | 48 | candidate |
| 1.521423 d | 93.79 | 0.6 | 4.547 | 52 | alias |
| 2.236975 d | 101.3 | 0.767 | 4.524 | 35 | alias |
| 0.9017308 d | 77.42 | 0.484 | 4.355 | 87 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

