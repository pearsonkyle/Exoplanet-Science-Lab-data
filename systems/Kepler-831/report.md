# Kepler-831

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271346561 | 10 | 30 min, 10 min, 2 min | 91,962 | 2458683 to 2460559 |
| Kepler | kplr007211221 | 16 | 29 min, 59 s | 114,971 | 2454965 to 2456424 |

## Kepler-831 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| Kepler | 217 | folded (SNR 29.7) | — | 0.01238 +0.00031 −0.00032 | 87.27 +0.30 −0.29 | 0.635 +0.043 −0.048 | 13.36 +0.52 −0.53 | 2.543 +0.059 −0.064 | 153 +8 −8 | ok, 171 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 245 transits folded at one period: T0 2455695.06721 ± 0.00215, P 5.6215626 ± 0.0000287 d, 142 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-831 b folded, Kepler](figures/Kepler-831_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-831 b subtracted; 91,560 points over 1875.84 d, white noise 8090 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.13024 d | 14520 | 2.42 | 6.506 | 2 | candidate (single event: one transit carries 82% of the SNR²) |
| 71.28295 d | 12380 | 4 | 6.429 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 89.04222 d | 14250 | 2.86 | 6.382 | 2 | candidate (single event: one transit carries 80% of the SNR²) |
| 98.60675 d | 12730 | 3.1 | 6.365 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 99.67864 d | 12960 | 2.42 | 6 | 2 | alias (single event: one transit carries 82% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-831 b subtracted; 114,674 points over 1459.45 d, white noise 141.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.614328 d | 32.37 | 0.478 | 5.691 | 23 | alias |
| 2.478966 d | 39.6 | 0.502 | 5.681 | 15 | candidate |
| 77.66518 d | 118.6 | 1.6 | 5.636 | 17 | alias |
| 3.776088 d | 31.14 | 1.18 | 5.513 | 137 | alias |
| 0.6429795 d | 18.21 | 0.559 | 5.386 | 57 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

