# K2-213

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 257435562 | 2 | 2 min | 24,979 | 2459448 to 2459498 |
| K2 | ktwo220341183 | 1 | 29 min | 3,314 | 2457392 to 2457471 |

## K2-213 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.18) | — | — | — | — | — | — | — | not run |
| K2 | 9 | not recovered (fold SNR 5.55) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.18; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.55; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-213 b subtracted; 24,876 points over 50.653 d, white noise 2718 ppm; periods 0.5 to 25.326 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.961902 d | 2216 | 0.476 | 6.313 | 6 | candidate |
| 6.156873 d | 1750 | 0.746 | 5.731 | 5 | alias |
| 8.208869 d | 1264 | 1.45 | 5.69 | 5 | residue |
| 4.77832 d | 927 | 1.64 | 5.452 | 8 | candidate |
| 6.054536 d | 1245 | 1.2 | 5.361 | 6 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-213 b subtracted; 3,212 points over 78.4782 d, white noise 84.84 ppm; periods 0.5 to 39.239 d; the periodogram's noise floor is SNR 6.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.17649 d | 552.9 | 12.8 | 30.45 | 3 | alias (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 460.5; odd/even depths differ by 29.2σ; odd/even depths differ by 29.3σ (1194 and 117 ppm): an eclipsing binary at 44.3530 d?) |
| 25.85398 d | 1058 | 2.03 | 20.77 | 2 | residue (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even transits offset by -65.1 min (8.9σ): an eccentric eclipsing binary at 51.7080 d?) |
| 11.10149 d | 221.9 | 13.1 | 20.23 | 7 | alias (single event: one transit carries 94% of the SNR²; inconsistent depths: χ²/dof 231.8; odd/even depths differ by 22.3σ; odd/even depths differ by 22.7σ (546 and 32 ppm): an eclipsing binary at 22.2030 d?) |
| 7.740309 d | 152.2 | 12.6 | 16.5 | 10 | alias (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 171.4; odd/even depths differ by 13.6σ; odd/even depths differ by 13.5σ (289 and 40 ppm): an eclipsing binary at 15.4806 d?) |
| 6.461506 d | 403.4 | 1.29 | 15.07 | 7 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 91.5; odd/even depths differ by 23.2σ; odd/even depths differ by 12.5σ (77 and 747 ppm): an eclipsing binary at 12.9230 d?) |

![Periodogram, K2](figures/residual_k2.svg)

