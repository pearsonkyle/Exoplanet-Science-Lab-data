# K2-33

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 49040478 | 1 | 2 min | 12,680 | 2460775 to 2460800 |
| K2 | ktwo205117205 | 1 | 29 min | 2,327 | 2456894 to 2456972 |

## K2-33 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 5.86) | — | — | — | — | — | — | — | not run |
| K2 | 8 | folded (SNR 11.7) | — | 0.04301 +0.00208 −0.00215 | 88.03 +1.36 −1.23 | 0.364 +0.193 −0.249 | 10.46 +0.78 −0.77 | 3.868 +0.225 −0.315 | 1850 +183 −180 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.86; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 12 transits folded at one period: T0 2456925.91017 ± 0.00354, P 5.4674487 ± 0.00102 d, 1980 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-33 b folded, K2](figures/K2-33_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-33 b subtracted; 12,608 points over 24.3013 d, white noise 5980 ppm; periods 0.5 to 11.673 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.811422 d | 3134 | 0.587 | 5.3 | 9 | alias |
| 0.5519407 d | 845.6 | 1.81 | 4.604 | 32 | alias |
| 2.637925 d | 2120 | 1.74 | 4.495 | 5 | unstable |
| 0.8759471 d | 1723 | 0.613 | 4.348 | 20 | candidate |
| 1.104033 d | 1243 | 1.54 | 4.318 | 15 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-33 b subtracted; 2,155 points over 65.6472 d, white noise 975.2 ppm; periods 0.5 to 29.544 d; the periodogram's noise floor is SNR 7.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.131901 d | 1713 | 4.8 | 14.91 | 14 | alias (inconsistent depths: χ²/dof 25.8; odd/even transits offset by 109.0 min (5.3σ): an eccentric eclipsing binary at 8.2638 d?) |
| 13.10355 d | 5439 | 2.34 | 14.81 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 3.101454 d | 1636 | 3.38 | 14.7 | 17 | alias (inconsistent depths: χ²/dof 18.3; odd/even depths differ by 4.9σ; odd/even depths differ by 4.8σ (1085 and 2167 ppm): an eclipsing binary at 6.2029 d?) |
| 2.066543 d | 1073 | 3.95 | 13.8 | 27 | alias (inconsistent depths: χ²/dof 27.6; odd/even depths differ by 9.7σ; odd/even depths differ by 9.0σ (494 and 1889 ppm): an eclipsing binary at 4.1331 d?; odd/even transits offset by 62.9 min (4.7σ): an eccentric eclipsing binary at 4.1331 d?; secondary eclipse at phase 0.809, 70% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 4.367316 d | 2653 | 2.45 | 13.03 | 9 | unstable (inconsistent depths: χ²/dof 24.6) |

![Periodogram, K2](figures/residual_k2.svg)

