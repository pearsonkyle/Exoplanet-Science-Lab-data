# Kepler-1353

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271960006 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr007047824 | 16 | 29 min | 63,170 | 2455003 to 2456424 |

## Kepler-1353 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | folded (SNR 14.5) | — | 0.02106 +0.00082 −0.00086 | 89.21 +0.11 −0.10 | 0.625 +0.053 −0.072 | 45.24 +1.84 −1.79 | 3.386 +0.142 −0.134 | 444 +35 −36 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 57 transits folded at one period: T0 2455715.83966 ± 0.00278, P 24.7546045 ± 0.000168 d, 374 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1353 b folded, Kepler](figures/Kepler-1353_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1353 b subtracted; 36,398 points over 52.6539 d, white noise 38070 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.762789 d | 20180 | 0.677 | 5.94 | 8 | candidate |
| 5.804416 d | 18660 | 0.578 | 5.393 | 9 | candidate |
| 17.94799 d | 20080 | 1.47 | 5.336 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 13.3491 d | 19260 | 1.19 | 5.335 | 4 | candidate |
| 5.932972 d | 18530 | 0.64 | 5.324 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1353 b subtracted; 62,948 points over 1421.19 d, white noise 422.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.466112 d | 171.2 | 1.36 | 7.197 | 116 | threshold |
| 61.52205 d | 270.6 | 3.08 | 6.165 | 20 | candidate |
| 16.93233 d | 226.7 | 1.13 | 6.164 | 22 | alias (one transit deviates (epoch 8, -3.9σ; another planet's transit or a gap's edge?)) |
| 12.92999 d | 231.5 | 0.776 | 6.01 | 0 |  (0 transits with data) |
| 11.33153 d | 150.5 | 1.38 | 5.607 | 93 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

