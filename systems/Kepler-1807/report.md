# Kepler-1807

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159763602 | 4 | 2 min | 71,504 | 2460313 to 2460559 |
| Kepler | kplr008494542 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1807 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 123 | folded (SNR 19.9) | — | 0.01601 +0.00101 −0.00095 | 85.60 +0.29 −0.32 | 0.951 +0.007 −0.008 | 12.39 +0.78 −0.76 | 2.403 +0.105 −0.083 | 256 +33 −29 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 134 transits folded at one period: T0 2455697.32039 ± 0.00194, P 10.8606222 ± 0.0000499 d, 181 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1807 b folded, Kepler](figures/Kepler-1807_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1807 b subtracted; 71,138 points over 246.344 d, white noise 11360 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.745965 d | 4285 | 0.555 | 6.197 | 21 | candidate |
| 3.076074 d | 1270 | 3.85 | 5.962 | 33 | candidate |
| 3.421358 d | 2104 | 1.18 | 5.19 | 29 | candidate |
| 0.8366067 d | 1199 | 0.85 | 5.152 | 122 | candidate |
| 4.437011 d | 1931 | 1.57 | 5.024 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1807 b subtracted; 64,564 points over 1459.45 d, white noise 185.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.99798 d | 97.45 | 3.95 | 5.58 | 19 | candidate |
| 69.38754 d | 87.1 | 3.94 | 5.531 | 22 | candidate |
| 2.571904 d | 37.24 | 0.908 | 5.44 | 0 |  (0 transits with data) |
| 8.0317 d | 75.84 | 0.648 | 5.282 | 0 |  (0 transits with data) |
| 3.637999 d | 34.93 | 1.33 | 5.158 | 246 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

