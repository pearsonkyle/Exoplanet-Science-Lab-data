# K2-156

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 176868262 | 2 | 2 min | 25,532 | 2459554 to 2460799 |
| K2 | ktwo201110617 | 1 | 29 min | 2,344 | 2457583 to 2457652 |

## K2-156 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 4.09) | — | — | — | — | — | — | — | not run |
| K2 | 60 | folded (SNR 8.77) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.09; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 85 transits folded at one period: T0 2457617.29657 ± 0.00119, P 0.8133783 ± 0.0000486 d, 299 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-156 b subtracted; 25,413 points over 1244.73 d, white noise 3630 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.852523 d | 1609 | 0.592 | 6.134 | 14 | candidate |
| 2.274579 d | 1320 | 0.669 | 5.897 | 17 | candidate |
| 2.749735 d | 710.4 | 2.63 | 5.708 | 14 | candidate |
| 7.60749 d | 1694 | 1.27 | 5.675 | 5 | candidate (single event: one transit carries 55% of the SNR²) |
| 4.228147 d | 1049 | 2.28 | 5.549 | 7 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-156 b subtracted; 2,268 points over 69.0389 d, white noise 194.6 ppm; periods 0.5 to 31.031 d; the periodogram's noise floor is SNR 11.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.59309 d | 3171 | 2.59 | 30.1 | 3 | residue (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 125.1; odd/even depths differ by 12.1σ; odd/even depths differ by 12.3σ (6057 and 2589 ppm): an eclipsing binary at 45.1862 d?) |
| 11.2972 d | 2725 | 1.99 | 29.12 | 5 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 131.7; odd/even depths differ by 15.8σ; odd/even depths differ by 14.9σ (312 and 3563 ppm): an eclipsing binary at 22.5944 d?) |
| 15.80249 d | 6874 | 1.79 | 26.51 | 1 |  (1 transit with data) |
| 17.27326 d | 7189 | 1.7 | 26.27 | 1 |  (1 transit with data) |
| 7.528129 d | 2151 | 2.29 | 25.56 | 6 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 111.6; odd/even depths differ by 3.8σ; odd/even transits offset by 19.4 min (12.7σ): an eccentric eclipsing binary at 15.0563 d?) |

![Periodogram, K2](figures/residual_k2.svg)

