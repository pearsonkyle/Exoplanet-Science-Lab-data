# Kepler-1574

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26583108 | 2 | 2 min | 33,374 | 2460507 to 2460559 |
| Kepler | kplr011611275 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1574 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 193 | folded (SNR 10.9) | — | 0.01174 +0.00053 −0.00057 | 87.77 +0.67 −0.50 | 0.533 +0.082 −0.138 | 13.63 +0.87 −0.78 | 3.335 +0.155 −0.087 | 138 +13 −13 | ok, 191 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 209 transits folded at one period: T0 2455690.97321 ± 0.00323, P 6.9424522 ± 0.0000532 d, 119 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1574 b folded, Kepler](figures/Kepler-1574_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1574 b subtracted; 33,211 points over 52.654 d, white noise 21460 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.679939 d | 10750 | 0.33 | 5.828 | 17 | candidate |
| 12.63145 d | 10780 | 1.22 | 5.446 | 4 | candidate |
| 1.340021 d | 5662 | 0.491 | 5.257 | 34 | alias |
| 1.443315 d | 2374 | 3.18 | 5.249 | 32 | candidate |
| 0.7215479 d | 1493 | 3.32 | 4.937 | 66 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1574 b subtracted; 64,565 points over 1459.45 d, white noise 356 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.596203 d | 93.96 | 0.548 | 5.662 | 0 |  (0 transits with data) |
| 2.492336 d | 66.68 | 0.77 | 4.901 | 0 |  (0 transits with data) |
| 6.3053 d | 97.64 | 0.888 | 4.893 | 0 |  (0 transits with data) |
| 6.139962 d | 94.4 | 0.957 | 4.883 | 0 |  (0 transits with data) |
| 7.432138 d | 56.11 | 3.19 | 4.878 | 182 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

