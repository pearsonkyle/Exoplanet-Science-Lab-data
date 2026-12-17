# Kepler-668

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350813835 | 2 | 2 min | 29,428 | 2460480 to 2460559 |
| Kepler | kplr011391957 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-668 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 127 | folded (SNR 41.3) | — | 0.02944 +0.00085 −0.00086 | 88.46 +0.22 −0.21 | 0.602 +0.052 −0.065 | 22.26 +1.02 −0.96 | 2.390 +0.067 −0.049 | 867 +51 −50 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 139 transits folded at one period: T0 2455698.00598 ± 0.00192, P 8.3538949 ± 0.0000381 d, 879 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-668 b folded, Kepler](figures/Kepler-668_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-668 b subtracted; 29,267 points over 79.3179 d, white noise 24630 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.228909 d | 5899 | 0.638 | 5.078 | 32 | candidate |
| 0.763301 d | 5384 | 0.39 | 4.787 | 56 | candidate |
| 1.134492 d | 6387 | 0.408 | 4.765 | 38 | candidate |
| 1.097991 d | 5973 | 0.457 | 4.734 | 38 | candidate |
| 4.544003 d | 2933 | 7.13 | 4.668 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-668 b subtracted; 51,330 points over 1459.45 d, white noise 446.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.24239 d | 291.6 | 1.12 | 6.537 | 16 | candidate |
| 13.70635 d | 209.4 | 1.47 | 6.404 | 77 | candidate |
| 6.150692 d | 179.3 | 0.916 | 6.3 | 0 |  (0 transits with data) |
| 1.022762 d | 92.04 | 0.465 | 5.653 | 0 |  (0 transits with data) |
| 4.568805 d | 101.8 | 1.53 | 5.386 | 228 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

