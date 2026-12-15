# Kepler-1460

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 352011765 | 3 | 2 min | 47,169 | 2460480 to 2460559 |
| Kepler | kplr008151055 | 14 | 29 min | 54,964 | 2455185 to 2456424 |

## Kepler-1460 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.54) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | folded (SNR 15.4) | — | 0.02991 +0.00119 −0.00121 | 89.20 +0.06 −0.05 | 0.803 +0.025 −0.032 | 57.63 +2.39 −2.32 | 2.565 +0.100 −0.091 | 895 +73 −71 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 42 transits folded at one period: T0 2455791.95315 ± 0.00202, P 29.9633562 ± 0.000169 d, 745 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1460 b folded, Kepler](figures/Kepler-1460_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1460 b subtracted; 46,913 points over 79.3176 d, white noise 40420 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.282702 d | 20620 | 0.453 | 6.165 | 13 | candidate |
| 22.05143 d | 26830 | 0.886 | 5.434 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 6.510124 d | 13140 | 1.01 | 5.397 | 11 | candidate |
| 1.905332 d | 9169 | 0.646 | 5.312 | 34 | alias |
| 0.9526685 d | 8544 | 0.377 | 5.28 | 66 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1460 b subtracted; 54,781 points over 1238.54 d, white noise 567.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.968062 d | 192.9 | 0.355 | 6.063 | 0 |  (0 transits with data) |
| 7.646359 d | 233.1 | 0.9 | 5.909 | 0 |  (0 transits with data) |
| 6.290841 d | 297.9 | 0.457 | 5.898 | 0 |  (0 transits with data) |
| 4.229015 d | 184.5 | 0.742 | 5.69 | 0 |  (0 transits with data) |
| 3.823192 d | 238.9 | 0.38 | 5.56 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

