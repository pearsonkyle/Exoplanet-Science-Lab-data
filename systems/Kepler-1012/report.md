# Kepler-1012

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158986490 | 11 | 30 min, 10 min, 2 min | 99,122 | 2458683 to 2460559 |
| Kepler | kplr009704384 | 18 | 29 min | 65,260 | 2454954 to 2456424 |

## Kepler-1012 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 244 | folded (SNR 42.1) | — | 0.01235 +0.00028 −0.00025 | 89.19 +0.56 −0.63 | 0.200 +0.144 −0.137 | 14.06 +0.43 −0.49 | 2.947 +0.072 −0.063 | 152 +7 −6 | ok, 235 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 266 transits folded at one period: T0 2455686.92599 ± 0.00256, P 5.5086102 ± 0.0000332 d, 160 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1012 b folded, Kepler](figures/Kepler-1012_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1012 b subtracted; 98,597 points over 1875.84 d, white noise 5119 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.46819 d | 72650 | 0.414 | 20.2 | 0 |  (0 transits with data) |
| 71.0749 d | 25140 | 0.405 | 12.45 | 2 | alias (odd/even depths differ by 7.8σ (36324 and 783 ppm): an eclipsing binary at 142.1498 d?) |
| 82.1744 d | 8784 | 1.13 | 10.23 | 2 | candidate |
| 24.91063 d | 7729 | 0.299 | 8.495 | 4 | alias (odd/even depths differ by 7.3σ (17499 and 3552 ppm): an eclipsing binary at 49.8213 d?) |
| 23.93077 d | 7454 | 0.268 | 8.303 | 4 | alias (odd/even depths differ by 3.8σ (10531 and 3757 ppm): an eclipsing binary at 47.8615 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1012 b subtracted; 65,018 points over 1470.42 d, white noise 121.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.62798 d | 74.32 | 8.58 | 9.24 | 17 | residue (inconsistent depths: χ²/dof 6.5; odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (28 and 108 ppm): an eclipsing binary at 143.2560 d?) |
| 81.42021 d | 115.5 | 3.56 | 8.367 | 16 | candidate (inconsistent depths: χ²/dof 9.5) |
| 7.174513 d | 27.09 | 3.84 | 7.274 | 190 | candidate (inconsistent depths: χ²/dof 3.4) |
| 6.689616 d | 25.94 | 3.84 | 7.252 | 206 | candidate (inconsistent depths: χ²/dof 2.4) |
| 3.46023 d | 18.31 | 3.69 | 6.904 | 391 | candidate (inconsistent depths: χ²/dof 2.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

