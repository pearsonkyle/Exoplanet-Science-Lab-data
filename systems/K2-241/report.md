# K2-241

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 152805642 | 2 | 2 min | 25,675 | 2459554 to 2460799 |
| K2 | ktwo201092629 | 1 | 29 min | 2,392 | 2457583 to 2457652 |

## K2-241 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.87) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 2 | 5.28 | 0.02889 +0.00084 −0.00080 | 89.61 +0.18 −0.12 | 0.304 +0.086 −0.137 | 44.91 +0.63 −0.59 | 4.478 +0.121 −0.114 | 835 +49 −46 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.87; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-241 b folded, K2](figures/K2-241_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-241 b subtracted; 25,557 points over 1244.79 d, white noise 1982 ppm; periods 0.5 to 23.862 d; the periodogram's noise floor is SNR 4.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.53205 d | 1033 | 2.42 | 6.693 | 3 | candidate |
| 5.95981 d | 975.7 | 1.39 | 6.533 | 6 | candidate |
| 3.859345 d | 831.2 | 1.41 | 6.516 | 8 | candidate |
| 2.979931 d | 675.3 | 1.41 | 6.442 | 12 | candidate |
| 4.70403 d | 509.3 | 3.71 | 6.335 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-241 b subtracted; 2,332 points over 69.0389 d, white noise 84.49 ppm; periods 0.5 to 29.421 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.83498 d | 1074 | 2.87 | 16.14 | 1 |  (1 transit with data) |
| 26.75182 d | 961.9 | 3.31 | 15.76 | 1 |  (1 transit with data; odd/even depths differ by 10.0σ (54 and 1078 ppm): an eclipsing binary at 53.5036 d?) |
| 23.91507 d | 821.4 | 3.35 | 14.44 | 1 |  (1 transit with data) |
| 25.30628 d | 715.5 | 4.09 | 14.42 | 2 | unstable (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -7.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.8σ; odd/even depths differ by 8.9σ (99 and 1025 ppm): an eclipsing binary at 50.6126 d?) |
| 13.0288 d | 562.2 | 3.91 | 12.68 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 3, -8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ (587 and 129 ppm): an eclipsing binary at 26.0576 d?) |

![Periodogram, K2](figures/residual_k2.svg)

