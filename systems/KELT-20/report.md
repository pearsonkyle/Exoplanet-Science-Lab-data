# KELT-20

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 69679391 | 7 | 2 min | 119,092 | 2458683 to 2460533 |

## KELT-20 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | 48 | 0.155 | 0.11537 +0.00011 −0.00011 | 86.03 +0.04 −0.04 | 0.516 +0.004 −0.004 | 7.46 +0.02 −0.02 | 3.537 +0.002 −0.002 | 13310 +26 −25 | ok, 48 windows |

**All missions on one line:** 48 times over 5.1 yr; T0 2459848.138111 ± 0.000021, P 3.47410149 ± 1.3e-7 d; χ²ᵣ 1.71, scatter 0.2109 min (median error 0.155 min). Flags: period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): 66.32 ± 15.7 ms/yr (ΔBIC -26.54).

![O − C of KELT-20 b](figures/KELT-20_b_oc.svg)

![KELT-20 b folded, TESS](figures/KELT-20_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-20 b subtracted; 118,492 points over 1849.78 d, white noise 339.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.42037 d | 1801 | 2.65 | 16.35 | 1 |  (1 transit with data; odd/even depths differ by 7.2σ (1830 and 507 ppm): an eclipsing binary at 190.8407 d?) |
| 80.37384 d | 942.1 | 2.95 | 14.59 | 2 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 20, 5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 9.1σ (527 and 1839 ppm): an eclipsing binary at 160.7477 d?) |
| 88.41123 d | 940.6 | 2.95 | 14.58 | 2 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 18, 5.5σ; another planet's transit or a gap's edge?)) |
| 58.94082 d | 940.6 | 2.95 | 14.58 | 2 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 27, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 9.1σ (1840 and 527 ppm): an eclipsing binary at 117.8816 d?) |
| 55.42174 d | 832.8 | 5.32 | 14.16 | 2 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 29, 5.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

