# Kepler-1506

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122298422 | 1 | 2 min | 16,484 | 2460480 to 2460506 |
| Kepler | kplr006118370 | 14 | 29 min | 54,969 | 2455185 to 2456424 |

## Kepler-1506 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 82 | folded (SNR 7.14) | — | 0.01172 +0.00085 −0.00088 | 87.73 +0.83 −0.63 | 0.569 +0.113 −0.187 | 14.22 +1.19 −1.07 | 6.330 +0.458 −0.485 | 137 +21 −20 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 87 transits folded at one period: T0 2455798.99570 ± 0.00854, P 14.0325620 ± 0.000335 d, 132 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1506 b folded, Kepler](figures/Kepler-1506_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1506 b subtracted; 16,385 points over 26.4088 d, white noise 61560 ppm; periods 0.5 to 13.204 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.167762 d | 13730 | 1.17 | 4.737 | 18 | candidate |
| 1.495502 d | 27970 | 0.344 | 4.605 | 14 | candidate |
| 2.897783 d | 21590 | 0.968 | 4.507 | 8 | candidate |
| 2.510446 d | 28200 | 0.504 | 4.495 | 9 | candidate |
| 5.471803 d | 33920 | 0.791 | 4.491 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1506 b subtracted; 54,793 points over 1238.54 d, white noise 507.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.011885 d | 96.14 | 0.434 | 5.297 | 0 |  (0 transits with data) |
| 8.097745 d | 150.2 | 1.36 | 5.133 | 103 | candidate |
| 2.141866 d | 110.4 | 0.65 | 5.097 | 0 |  (0 transits with data) |
| 9.82746 d | 171.5 | 1.23 | 5.079 | 58 | candidate |
| 11.69887 d | 202.7 | 1.06 | 5.029 | 19 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

