# K2-393

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279046938 | 2 | 2 min | 25,156 | 2459448 to 2460828 |
| K2 | ktwo246429049 | 2 | 29 min | 3,506 | 2457739 to 2458384 |

## K2-393 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.95) | — | — | — | — | — | — | — | not run |
| K2 | 6 | folded (SNR 7.55) | — | 0.01741 +0.00259 −0.00248 | 87.78 +0.89 −0.71 | 0.724 +0.124 −0.259 | 18.51 +2.29 −2.56 | 3.095 +0.589 −0.516 | 303 +97 −80 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.95; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 9 transits folded at one period: T0 2458061.99750 ± 0.00275, P 10.4054314 ± 0.000154 d, 374 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-393 b folded, K2](figures/K2-393_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-393 b subtracted; 25,029 points over 1380.64 d, white noise 2139 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.358464 d | 652.6 | 0.565 | 5.734 | 27 | candidate |
| 5.204053 d | 769.4 | 1.39 | 5.697 | 8 | residue (single event: one transit carries 54% of the SNR²) |
| 3.63621 d | 726 | 1.23 | 5.691 | 10 | candidate |
| 2.888901 d | 924.8 | 0.557 | 5.594 | 13 | candidate |
| 5.481524 d | 483.9 | 4.24 | 5.458 | 6 | alias (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-393 b subtracted; 3,365 points over 645.067 d, white noise 160.5 ppm; periods 0.5 to 42.047 d; the periodogram's noise floor is SNR 7.09. Listed: 38.37351 d (1861 ppm, SNR 19.45, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.55631 d | 1679 | 1.48 | 22.17 | 3 | residue (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 64.5; odd/even depths differ by 10.4σ; odd/even depths differ by 10.4σ (114 and 2093 ppm): an eclipsing binary at 39.1126 d?) |
| 37.7782 d | 2031 | 3.05 | 21.61 | 2 | residue (single event: one transit carries 72% of the SNR²; odd/even depths differ by 7.3σ (2314 and 1167 ppm): an eclipsing binary at 75.5564 d?) |
| 39.08587 d | 2270 | 4.33 | 21.03 | 2 | residue (single event: one transit carries 67% of the SNR²; odd/even depths differ by 3.5σ (2390 and 1703 ppm): an eclipsing binary at 78.1717 d?) |
| 35.35018 d | 2639 | 1.96 | 20.18 | 1 |  (1 transit with data) |
| 36.45771 d | 2276 | 2.16 | 19.91 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
