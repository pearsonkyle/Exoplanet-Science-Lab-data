# Kepler-1941

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351191396 | 4 | 2 min | 67,613 | 2460368 to 2460584 |
| Kepler | kplr011465651 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1941 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.77) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 11.3) | — | 0.01382 +0.00070 −0.00067 | 89.39 +0.43 −0.47 | 0.406 +0.226 −0.266 | 37.92 +3.77 −5.04 | 5.782 +0.271 −0.270 | 191 +20 −18 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 47 transits folded at one period: T0 2455690.68382 ± 0.00541, P 31.3349522 ± 0.000403 d, 176 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1941 b folded, Kepler](figures/Kepler-1941_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1941 b subtracted; 67,287 points over 216.64 d, white noise 18950 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.2086 d | 2799 | 0.765 | 5.454 | 78 | candidate |
| 21.72199 d | 10500 | 0.861 | 5.417 | 5 | candidate |
| 7.873853 d | 4701 | 1.81 | 5.282 | 11 | alias |
| 6.106644 d | 5430 | 0.976 | 5.092 | 14 | candidate |
| 0.7141724 d | 3306 | 0.289 | 5.072 | 127 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1941 b subtracted; 64,583 points over 1459.45 d, white noise 304.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.087707 d | 63.29 | 0.956 | 5.35 | 0 |  (0 transits with data) |
| 18.87152 d | 114.7 | 1.68 | 5.221 | 72 | alias |
| 4.298444 d | 69.93 | 1.03 | 5.148 | 29 | candidate |
| 21.10153 d | 107.1 | 2.14 | 5.135 | 63 | candidate |
| 1.436182 d | 57.76 | 0.473 | 4.984 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

