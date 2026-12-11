# K2-99

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 176966903 | 1 | 2 min | 11,173 | 2460775 to 2460799 |
| K2 | ktwo212803289 | 2 | 29 min, 59 s | 98,372 | 2457218 to 2458247 |

## K2-99 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 4.62 | 0.04246 +0.00120 −0.00122 | 88.59 +0.43 −0.27 | 0.337 +0.061 −0.101 | 12.93 +0.13 −0.13 | 11.501 +0.291 −0.220 | 1803 +103 −102 | ok, 1 window |
| K2 | 8 | 8 | 6.98 | 0.03761 +0.00046 −0.00045 | 88.54 +0.17 −0.16 | 0.347 +0.035 −0.039 | 12.94 +0.13 −0.15 | 11.396 +0.092 −0.089 | 1414 +35 −33 | ok, 8 windows |

**All missions on one line:** 9 times over 9.7 yr; T0 2458365.191495 ± 0.006650, P 18.24783612 ± 9.8e-5 d; χ²ᵣ 22.87, scatter 49.92 min (median error 6.74 min). Flags: excess scatter.

Period change (not significant): 5526 ± 6270 ms/yr (ΔBIC -15.58).

![O − C of K2-99 b](figures/K2-99_b_oc.svg)

![K2-99 b folded, TESS](figures/K2-99_b_tess_fold.svg)

![K2-99 b folded, K2](figures/K2-99_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-99 b subtracted; 11,097 points over 23.668 d, white noise 1377 ppm; periods 0.5 to 10.502 d; the periodogram's noise floor is SNR 4.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.340137 d | 1159 | 3.15 | 7.462 | 2 | candidate (single event: one transit carries 83% of the SNR²) |
| 9.509079 d | 1135 | 3.31 | 7.421 | 2 | candidate (single event: one transit carries 84% of the SNR²) |
| 10.39194 d | 1526 | 3.85 | 7.301 | 1 |  (1 transit with data) |
| 6.948569 d | 1542 | 3.09 | 7.105 | 3 | alias (single event: one transit carries 100% of the SNR²) |
| 5.744218 d | 793.9 | 4.05 | 7.004 | 4 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.3σ (169 and 1229 ppm): an eclipsing binary at 11.4884 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-99 b subtracted; 97,653 points over 1028.64 d, white noise 96.17 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 17.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.58105 d | 2759 | 7.42 | 60 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, -10.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.0σ; odd/even depths differ by 13.5σ (3202 and 1895 ppm): an eclipsing binary at 167.1621 d?) |
| 70.72243 d | 2759 | 7.42 | 60 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, -10.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.0σ; odd/even depths differ by 13.5σ (3201 and 1895 ppm): an eclipsing binary at 141.4449 d?) |
| 91.93915 d | 2757 | 7.42 | 59.99 | 2 | untested (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, -10.6σ; another planet's transit or a gap's edge?)) |
| 76.61596 d | 2757 | 7.42 | 59.99 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, -10.6σ; another planet's transit or a gap's edge?)) |
| 87.33759 d | 2134 | 15.8 | 56.95 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -13.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.6σ; odd/even depths differ by 20.8σ (2596 and 1072 ppm): an eclipsing binary at 174.6752 d?; odd/even transits offset by 190.4 min (6.8σ): an eccentric eclipsing binary at 174.6752 d?) |

![Periodogram, K2](figures/residual_k2.svg)

