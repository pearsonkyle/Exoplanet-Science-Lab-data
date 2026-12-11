# K2-179

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 14078624 | 4 | 2 min | 59,634 | 2459448 to 2460259 |
| K2 | ktwo211048999 | 1 | 29 min | 2,899 | 2457062 to 2457133 |

## K2-179 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | folded (SNR 7.68) | — | 0.03146 +0.00517 −0.00361 | 87.92 +1.50 −0.96 | 0.556 +0.252 −0.404 | 15.33 +0.42 −0.41 | 2.220 +0.396 −0.551 | 990 +352 −214 | ok, 16 windows |
| K2 | 11 | not recovered (fold SNR 5.13) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit; all 20 transits folded at one period: T0 2459854.37381 ± 0.00172, P 5.1722127 ± 0.0000381 d, 1270 ppm in the fold.

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.13; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

![K2-179 b folded, TESS](figures/K2-179_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-179 b subtracted; 59,429 points over 811.682 d, white noise 3439 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.25976 d | 1523 | 3.12 | 6.536 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 35.68017 d | 2690 | 1.14 | 6.458 | 3 | candidate |
| 14.65761 d | 976.8 | 2.55 | 5.733 | 7 | candidate |
| 12.1583 d | 832.3 | 3.15 | 5.064 | 6 | alias (single event: one transit carries 53% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (328 and 1351 ppm): an eclipsing binary at 24.3166 d?) |
| 6.546628 d | 1354 | 0.756 | 5.038 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-179 b subtracted; 2,794 points over 70.4487 d, white noise 233.9 ppm; periods 0.5 to 35.224 d; the periodogram's noise floor is SNR 15.6. Listed: 11.62618 d (11600 ppm, SNR 65.44, 6 transits); 34.46096 d (12480 ppm, SNR 39.38, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.62618 d | 11600 | 3.04 | 65.44 | 6 | threshold (inconsistent depths: χ²/dof 482.0) |
| 15.45361 d | 28580 | 1.24 | 64.31 | 1 | threshold (1 transit with data) |
| 25.26263 d | 25680 | 1.81 | 61.28 | 1 | threshold (1 transit with data; odd/even depths differ by 37.0σ (1698 and 26698 ppm): an eclipsing binary at 50.5253 d?) |
| 5.812828 d | 6917 | 1.87 | 53.71 | 11 | alias (inconsistent depths: χ²/dof 537.6; odd/even depths differ by 50.4σ; odd/even depths differ by 50.9σ (12905 and -321 ppm): an eclipsing binary at 11.6257 d?) |
| 3.875366 d | 6207 | 1.84 | 53.64 | 14 | residue (inconsistent depths: χ²/dof 451.3; odd/even transits offset by 29.8 min (25.5σ): an eccentric eclipsing binary at 7.7507 d?) |

![Periodogram, K2](figures/residual_k2.svg)

