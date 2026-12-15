# Kepler-1608

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184088195 | 1 | 2 min | 17,635 | 2460340 to 2460367 |
| Kepler | kplr004381429 | 13 | 29 min | 50,193 | 2455003 to 2456424 |

## Kepler-1608 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.95) | — | — | — | — | — | — | — | not run |
| Kepler | 67 | folded (SNR 9.14) | — | 0.01861 +0.00101 −0.00096 | 89.65 +0.24 −0.32 | 0.193 +0.168 −0.134 | 31.91 +1.72 −1.61 | 3.889 +0.210 −0.206 | 346 +38 −35 | ok, 67 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 71 transits folded at one period: T0 2455716.98961 ± 0.00508, P 16.4734101 ± 0.000204 d, 333 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1608 b folded, Kepler](figures/Kepler-1608_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1608 b subtracted; 17,533 points over 27.6586 d, white noise 141800 ppm; periods 0.5 to 13.829 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.796565 d | 74800 | 0.811 | 6.066 | 7 | candidate |
| 12.24398 d | 67760 | 2.13 | 5.684 | 3 | alias (single event: one transit carries 77% of the SNR²) |
| 2.109415 d | 72930 | 0.426 | 5.615 | 12 | candidate |
| 1.158637 d | 44090 | 0.597 | 5.439 | 22 | candidate |
| 6.645438 d | 64460 | 2.13 | 5.406 | 3 | alias (single event: one transit carries 81% of the SNR²; odd/even depths differ by 3.0σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1608 b subtracted; 50,041 points over 1421.19 d, white noise 730.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.1943 d | 544.7 | 1.4 | 5.698 | 21 | candidate |
| 6.873844 d | 357.9 | 0.555 | 5.679 | 0 |  (0 transits with data) |
| 5.677836 d | 287.8 | 0.704 | 5.582 | 0 |  (0 transits with data) |
| 14.65477 d | 395.7 | 0.901 | 5.529 | 0 |  (0 transits with data) |
| 2.877754 d | 224.7 | 0.557 | 5.463 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

