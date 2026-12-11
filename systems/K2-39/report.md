# K2-39

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 250977648 | 2 | 2 min | 25,523 | 2459448 to 2460829 |
| K2 | ktwo206247743 | 1 | 29 min | 3,183 | 2456977 to 2457046 |

## K2-39 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 9.32) | — | — | — | — | — | — | — | not run |
| K2 | 15 | 13 | 11.8 | 0.01910 +0.00122 −0.00058 | 83.74 +4.27 −6.05 | 0.415 +0.257 −0.273 | 3.79 +0.30 −0.65 | 8.819 +0.192 −0.164 | 365 +48 −22 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 9.32; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 0.2 yr; T0 2457008.452715 ± 0.002900, P 4.60531915 ± 7.2e-4 d; χ²ᵣ 1.941, scatter 15.8 min (median error 11.8 min). No flag.

No period stands out in the O − C.

![O − C of K2-39 b](figures/K2-39_b_oc.svg)

![K2-39 b folded, K2](figures/K2-39_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-39 b subtracted; 25,403 points over 1380.8 d, white noise 1038 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 3.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.608877 d | 303.8 | 8.93 | 8.082 | 8 | residue (one transit deviates (epoch 3, -3.4σ; another planet's transit or a gap's edge?)) |
| 9.155753 d | 424.2 | 6.59 | 7.21 | 4 | alias |
| 13.86082 d | 344.6 | 8.33 | 6.836 | 4 | candidate |
| 11.42553 d | 500.9 | 3.24 | 6.024 | 4 | candidate |
| 2.308385 d | 152.2 | 8.42 | 5.856 | 17 | alias (inconsistent depths: χ²/dof 3.9) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-39 b subtracted; 3,166 points over 69.0798 d, white noise 91.55 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.55827 d | 392.2 | 7.06 | 11.54 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.8σ; odd/even depths differ by 7.8σ (156 and 698 ppm): an eclipsing binary at 69.1165 d?) |
| 25.1422 d | 367.1 | 6.58 | 11.3 | 3 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 7.3σ (92 and 578 ppm): an eclipsing binary at 50.2844 d?) |
| 29.91579 d | 302.1 | 6.16 | 10.05 | 3 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.4σ (121 and 392 ppm): an eclipsing binary at 59.8316 d?) |
| 9.636819 d | 136.6 | 6.18 | 7.31 | 8 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 11.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.9σ (44 and 227 ppm): an eclipsing binary at 19.2736 d?) |
| 25.9155 d | 146.7 | 10.8 | 6.47 | 3 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

