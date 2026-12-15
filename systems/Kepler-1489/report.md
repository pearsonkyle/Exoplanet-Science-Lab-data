# Kepler-1489

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008409295 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1489 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 16 | folded (SNR 7.24) | — | 0.01604 +0.00099 −0.00111 | 89.31 +0.07 −0.07 | 0.744 +0.041 −0.050 | 61.25 +3.00 −2.54 | 7.117 +0.330 −0.381 | 257 +33 −34 | ok, 16 windows |

Kepler: too shallow to time transit by transit; all 17 transits folded at one period: T0 2455703.37597 ± 0.0103, P 82.2925565 ± 0.00202 d, 197 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1489 b folded, Kepler](figures/Kepler-1489_b_kepler_fold.svg)

## Kepler-1489 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1969 | not recovered (fold SNR 5.27) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.27; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1489 b, Kepler-1489 c subtracted; 64,604 points over 1459.45 d, white noise 360.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.18116 d | 164.6 | 1.62 | 6.092 | 69 | candidate |
| 47.31184 d | 214.7 | 2.38 | 5.87 | 25 | candidate |
| 3.054593 d | 85.83 | 0.717 | 5.238 | 0 |  (0 transits with data) |
| 1.793729 d | 74.63 | 0.555 | 5.218 | 0 |  (0 transits with data) |
| 1.611619 d | 76.7 | 0.456 | 5.138 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

