# Kepler-1066

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268379849 | 10 | 30 min, 2 min, 3 min | 139,354 | 2458683 to 2460559 |
| Kepler | kplr009790806 | 15 | 29 min | 52,204 | 2454954 to 2456424 |

## Kepler-1066 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 134 | not recovered (fold SNR 4.23) | — | — | — | — | — | — | — | not run |
| Kepler | 557 | folded (SNR 43.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 602 transits folded at one period: T0 2455689.10097 ± 0.00113, P 1.9315639 ± 0.00000515 d, 424 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1066 b subtracted; 138,800 points over 1875.84 d, white noise 5413 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.11282 d | 4583 | 4.63 | 9.103 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 92.61151 d | 4519 | 3.04 | 9.036 | 3 | candidate |
| 61.74101 d | 4519 | 3.04 | 9.036 | 3 | alias |
| 68.68765 d | 3131 | 3.3 | 8.491 | 6 | candidate |
| 88.25 d | 3893 | 4.63 | 8.355 | 3 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1066 b subtracted; 51,955 points over 1470.42 d, white noise 129.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.515285 d | 85.84 | 13.2 | 12.74 | 727 | threshold (inconsistent depths: χ²/dof 2.1) |
| 0.8491733 d | 82.76 | 7.82 | 12.64 | 1278 | threshold (inconsistent depths: χ²/dof 2.3) |
| 1.119478 d | 71.68 | 13 | 12.24 | 981 | threshold (inconsistent depths: χ²/dof 2.4) |
| 21.24672 d | 367.5 | 7.4 | 10.72 | 48 | threshold (inconsistent depths: χ²/dof 2.9; secondary eclipse at phase 0.201, 86% of the transit's depth (SNR 9.6): a companion that bright is a star (eclipsing binary)) |
| 2.663777 d | 126.2 | 5.64 | 10.27 | 409 | threshold (inconsistent depths: χ²/dof 2.4; odd/even transits offset by 206.7 min (3.2σ): an eccentric eclipsing binary at 5.3276 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

