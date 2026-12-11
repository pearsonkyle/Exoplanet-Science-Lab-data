# K2-337

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 20484888 | 5 | 2 min, 3 min | 63,334 | 2459526 to 2461063 |
| K2 | ktwo211770696 | 2 | 29 min, 59 s | 76,602 | 2457140 to 2458302 |

## K2-337 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.7) | — | — | — | — | — | — | — | not run |
| K2 | 8 | 7 | 9.64 | 0.01799 +0.00034 −0.00034 | 89.76 +0.16 −0.25 | 0.071 +0.074 −0.048 | 17.14 +0.27 −0.26 | 7.358 +0.093 −0.110 | 324 +12 −12 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.7; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 3.2 yr; T0 2458008.464525 ± 0.003770, P 16.27353084 ± 1.3e-4 d; χ²ᵣ 2.024, scatter 19.35 min (median error 9.64 min). No flag.

![O − C of K2-337 b](figures/K2-337_b_oc.svg)

![K2-337 b folded, K2](figures/K2-337_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-337 b subtracted; 63,074 points over 1536.7 d, white noise 3061 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 10.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.68219 d | 3831 | 17.5 | 14.36 | 2 | candidate (single event: one transit carries 92% of the SNR²; odd/even depths differ by 3.4σ (4252 and 2244 ppm): an eclipsing binary at 109.3644 d?) |
| 58.83613 d | 3947 | 8.1 | 13.96 | 1 |  (1 transit with data) |
| 56.19395 d | 2389 | 5.43 | 12.06 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 27, 5.6σ; another planet's transit or a gap's edge?)) |
| 41.40607 d | 2389 | 5.43 | 12.06 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 36, 5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 7.7σ (959 and 4004 ppm): an eclipsing binary at 82.8121 d?) |
| 34.20501 d | 2389 | 5.43 | 12.06 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 44, 5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 7.7σ (959 and 4004 ppm): an eclipsing binary at 68.4100 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-337 b subtracted; 76,352 points over 1162.73 d, white noise 237.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.66655 d | 581.5 | 7.86 | 22.7 | 2 | threshold (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, 5.3σ; another planet's transit or a gap's edge?)) |
| 85.53835 d | 581.5 | 7.86 | 22.7 | 2 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.7σ (444 and 796 ppm): an eclipsing binary at 171.0767 d?) |
| 79.42847 d | 581.5 | 7.86 | 22.7 | 2 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, 5.3σ; another planet's transit or a gap's edge?)) |
| 65.41168 d | 425.7 | 7.86 | 19.58 | 3 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 88.9; odd/even depths differ by 10.7σ; odd/even depths differ by 10.6σ (282 and 796 ppm): an eclipsing binary at 130.8234 d?) |
| 69.49704 d | 403.7 | 8.54 | 19.5 | 3 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 77.7; odd/even depths differ by 10.9σ; odd/even depths differ by 9.9σ (64 and 540 ppm): an eclipsing binary at 138.9941 d?) |

![Periodogram, K2](figures/residual_k2.svg)

