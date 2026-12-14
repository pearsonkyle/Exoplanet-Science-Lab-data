# Kepler-1334

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299217895 | 7 | 2 min | 106,797 | 2460286 to 2460584 |
| Kepler | kplr012456601 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1334 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| Kepler | 86 | folded (SNR 21.9) | — | 0.02210 +0.00064 −0.00067 | 88.68 +0.25 −0.20 | 0.573 +0.059 −0.086 | 24.89 +1.26 −1.20 | 4.068 +0.114 −0.096 | 488 +29 −29 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 93 transits folded at one period: T0 2455698.75832 ± 0.0034, P 15.6458720 ± 0.000126 d, 439 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1334 b folded, Kepler](figures/Kepler-1334_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1334 b subtracted; 106,142 points over 298.536 d, white noise 26500 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.7583 d | 8734 | 7.73 | 6.126 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 13.45562 d | 4597 | 2.37 | 5.481 | 13 | candidate |
| 12.29968 d | 8508 | 0.827 | 5.456 | 11 | candidate |
| 4.485311 d | 2487 | 3.03 | 5.425 | 35 | candidate |
| 9.995928 d | 6993 | 0.909 | 5.413 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1334 b subtracted; 64,568 points over 1459.45 d, white noise 480.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.663656 d | 260.8 | 0.346 | 5.519 | 0 |  (0 transits with data) |
| 1.362284 d | 92.3 | 0.469 | 5.383 | 0 |  (0 transits with data) |
| 11.44835 d | 153.8 | 1.38 | 5.352 | 92 | candidate |
| 9.072425 d | 204.7 | 0.613 | 5.292 | 0 |  (0 transits with data) |
| 3.931471 d | 111 | 0.888 | 5.193 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

