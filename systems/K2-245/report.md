# K2-245

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo201357643 | 1 | 29 min | 2,466 | 2457583 to 2457652 |

## K2-245 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 5 | 4 | 11.9 | 0.04969 +0.00163 −0.00196 | 88.36 +0.39 −0.26 | 0.473 +0.065 −0.109 | 16.55 +0.43 −0.42 | 5.160 +0.183 −0.172 | 2469 +165 −191 | ok, 4 windows |

**All missions on one line:** 4 times over 0.2 yr; T0 2457599.447539 ± 0.003350, P 11.89461534 ± 1.6e-3 d; χ²ᵣ 1.183, scatter 11.91 min (median error 11.9 min). No flag.

![O − C of K2-245 b](figures/K2-245_b_oc.svg)

![K2-245 b folded, K2](figures/K2-245_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-245 b subtracted; 2,429 points over 69.0389 d, white noise 393.4 ppm; periods 0.5 to 34.519 d; the periodogram's noise floor is SNR 3.83. Listed: 16.93466 d (3479 ppm, SNR 12.31, 3 transits); 8.480005 d (2395 ppm, SNR 11.21, 4 transits); 1.962845 d (902.2 ppm, SNR 11.13, 28 transits); 9.96337 d (2242 ppm, SNR 9.774, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.93466 d | 3479 | 1.99 | 12.31 | 3 | candidate (single event: one transit carries 60% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.7σ (2625 and 4736 ppm): an eclipsing binary at 33.8693 d?) |
| 8.480005 d | 2395 | 1.64 | 11.21 | 4 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 15.2; odd/even depths differ by 5.4σ; odd/even depths differ by 4.4σ (3360 and 1494 ppm): an eclipsing binary at 16.9600 d?) |
| 1.962845 d | 902.2 | 3.09 | 11.13 | 28 | threshold (inconsistent depths: χ²/dof 4.9) |
| 9.96337 d | 2242 | 1.87 | 9.774 | 4 | candidate (one transit deviates (epoch 4, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (3461 and 1794 ppm): an eclipsing binary at 19.9267 d?) |
| 0.9809175 d | 530.4 | 3.18 | 9.349 | 56 | alias (inconsistent depths: χ²/dof 4.2; odd/even depths differ by 6.1σ; odd/even depths differ by 6.0σ (876 and 189 ppm): an eclipsing binary at 1.9618 d?) |

![Periodogram, K2](figures/residual_k2.svg)
