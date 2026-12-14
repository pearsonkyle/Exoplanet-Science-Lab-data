# Kepler-1387

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63284044 | 6 | 2 min | 111,746 | 2459391 to 2460559 |
| Kepler | kplr007609553 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1387 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 70 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 582 | folded (SNR 14.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 631 transits folded at one period: T0 2455693.52348 ± 0.00135, P 2.2795428 ± 0.00000728 d, 99.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1387 b subtracted; 111,311 points over 1168.55 d, white noise 18500 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.04735 d | 10830 | 1.45 | 5.696 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 1.403934 d | 2550 | 0.657 | 5.575 | 109 | candidate |
| 11.99141 d | 3749 | 2.21 | 5.486 | 14 | candidate |
| 3.527889 d | 2644 | 1.38 | 5.45 | 46 | candidate |
| 12.72587 d | 7092 | 0.684 | 5.389 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1387 b subtracted; 64,540 points over 1459.45 d, white noise 254.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Listed: 20.51627 d (182.1 ppm, SNR 18.19, 70 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.51627 d | 182.1 | 6.43 | 18.19 | 70 | threshold (inconsistent depths: χ²/dof 5.9; secondary eclipse at phase 0.111, 61% of the transit's depth (SNR 10.9): a companion that bright is a star (eclipsing binary)) |
| 41.03138 d | 173.5 | 7.48 | 13.52 | 36 | alias (inconsistent depths: χ²/dof 7.6; secondary eclipse at phase 0.500, 91% of the transit's depth (SNR 11.9): a companion that bright is a star (eclipsing binary)) |
| 10.25798 d | 108.8 | 4.71 | 12.73 | 136 | alias (inconsistent depths: χ²/dof 4.3; odd/even depths differ by 12.2σ; odd/even depths differ by 12.2σ (2 and 210 ppm): an eclipsing binary at 20.5160 d?; secondary eclipse at phase 0.220, 63% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 61.54608 d | 179.1 | 7.61 | 11.5 | 24 | alias (inconsistent depths: χ²/dof 7.3; secondary eclipse at phase 0.332, 79% of the transit's depth (SNR 9.3): a companion that bright is a star (eclipsing binary)) |
| 1.205535 d | 23.73 | 6.71 | 9.674 | 1111 | threshold (inconsistent depths: χ²/dof 2.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

