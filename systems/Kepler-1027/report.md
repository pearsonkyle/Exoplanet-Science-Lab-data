# Kepler-1027

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158552426 | 10 | 30 min, 2 min | 159,865 | 2458683 to 2460533 |
| Kepler | kplr007269493 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1027 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 132 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 709 | folded (SNR 45) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 758 transits folded at one period: T0 2455689.60519 ± 0.00157, P 1.9078065 ± 0.00000705 d, 101 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1027 b subtracted; 159,227 points over 1849.77 d, white noise 4075 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.53771 d | 1452 | 3.04 | 5.692 | 4 | candidate |
| 94.14475 d | 1646 | 3.22 | 5.306 | 3 | candidate |
| 10.62792 d | 680.6 | 1.58 | 4.664 | 22 | candidate |
| 17.92216 d | 806 | 1.52 | 4.457 | 15 | candidate |
| 3.709573 d | 743.1 | 0.378 | 4.419 | 60 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1027 b subtracted; 65,040 points over 1470.42 d, white noise 98.78 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.02613 d | 134.2 | 6.16 | 15.98 | 15 | residue (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 91.1; odd/even depths differ by 9.9σ; odd/even depths differ by 10.4σ (47 and 222 ppm): an eclipsing binary at 164.0523 d?) |
| 86.49248 d | 119.9 | 6.26 | 14.8 | 17 | residue (single event: one transit carries 92% of the SNR²; inconsistent depths: χ²/dof 93.0; odd/even depths differ by 9.0σ; odd/even depths differ by 8.6σ (49 and 189 ppm): an eclipsing binary at 172.9850 d?) |
| 94.34485 d | 116.7 | 7.6 | 14.68 | 13 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 37.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.8σ; odd/even depths differ by 11.7σ (219 and 32 ppm): an eclipsing binary at 188.6897 d?) |
| 61.24486 d | 96.16 | 6.58 | 14.46 | 22 | residue (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 77.4; odd/even depths differ by 9.0σ; odd/even depths differ by 9.0σ (159 and 39 ppm): an eclipsing binary at 122.4897 d?) |
| 80.16141 d | 104.5 | 6.62 | 14.28 | 18 | residue (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 92.1; odd/even depths differ by 11.7σ; odd/even depths differ by 11.6σ (192 and 23 ppm): an eclipsing binary at 160.3228 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

