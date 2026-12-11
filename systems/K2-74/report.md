# K2-74

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 251018878 | 1 | 2 min | 15,730 | 2460804 to 2460829 |
| K2 | ktwo206268299 | 1 | 29 min | 2,937 | 2456978 to 2457046 |

## K2-74 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| K2 | 4 | folded (SNR 10.2) | — | 0.03044 +0.00112 −0.00102 | 89.62 +0.27 −0.33 | 0.195 +0.170 −0.136 | 29.50 +1.49 −1.57 | 5.076 +0.321 −0.278 | 927 +69 −61 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 4 transits folded at one period: T0 2457017.64603 ± 0.00632, P 19.6956245 ± 0.0063 d, 601 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-74 b folded, K2](figures/K2-74_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-74 b subtracted; 15,658 points over 24.7635 d, white noise 3479 ppm; periods 0.5 to 12.382 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.04551 d | 2705 | 1.17 | 5.448 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 9.167621 d | 1114 | 4.1 | 5.444 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 10.57275 d | 1893 | 1.43 | 5.212 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 1.922358 d | 978.8 | 1.5 | 5.079 | 10 | candidate |
| 11.61586 d | 1211 | 4.44 | 4.963 | 2 | alias (single event: one transit carries 87% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-74 b subtracted; 2,838 points over 68.4056 d, white noise 140.5 ppm; periods 0.5 to 34.203 d; the periodogram's noise floor is SNR 6.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.32095 d | 3986 | 2.27 | 26.02 | 1 |  (1 transit with data) |
| 34.18485 d | 1361 | 10 | 23.82 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -15.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.1σ; odd/even depths differ by 21.2σ (116 and 2535 ppm): an eclipsing binary at 68.3697 d?) |
| 26.89744 d | 1111 | 9.79 | 21.88 | 3 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 18.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.7σ; odd/even depths differ by 14.5σ (87 and 1582 ppm): an eclipsing binary at 53.7949 d?) |
| 21.02639 d | 886.7 | 8.3 | 19.74 | 4 | residue (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 216.2; odd/even depths differ by 19.5σ; odd/even depths differ by 19.5σ (19 and 1764 ppm): an eclipsing binary at 42.0528 d?) |
| 14.04005 d | 759.5 | 9.29 | 19.17 | 5 | residue (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 173.0; odd/even depths differ by 10.6σ; odd/even depths differ by 10.7σ (295 and 1143 ppm): an eclipsing binary at 28.0801 d?) |

![Periodogram, K2](figures/residual_k2.svg)

