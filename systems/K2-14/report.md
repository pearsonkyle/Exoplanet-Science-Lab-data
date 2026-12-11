# K2-14

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 366683184 | 2 | 2 min | 31,652 | 2459553 to 2460286 |
| K2 | ktwo201635569 | 1 | 29 min | 3,326 | 2456810 to 2456890 |

## K2-14 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 5.15) | — | — | — | — | — | — | — | not run |
| K2 | 9 | 8 | 5.44 | 0.10216 +0.00310 −0.00280 | 88.96 +0.11 −0.10 | 0.616 +0.047 −0.055 | 29.98 +0.73 −0.72 | 2.226 +0.065 −0.067 | 10436 +644 −564 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.15; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 0.2 yr; T0 2456853.291424 ± 0.001350, P 8.36868435 ± 5.3e-4 d; χ²ᵣ 1.366, scatter 5.317 min (median error 5.44 min). No flag.

![O − C of K2-14 b](figures/K2-14_b_oc.svg)

![K2-14 b folded, K2](figures/K2-14_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-14 b subtracted; 31,520 points over 732.529 d, white noise 32420 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.459726 d | 8872 | 0.597 | 5.787 | 30 | candidate |
| 0.6933299 d | 11010 | 0.177 | 5.691 | 64 | candidate |
| 1.129561 d | 12160 | 0.233 | 5.55 | 38 | candidate |
| 0.6225348 d | 3880 | 1.2 | 5.507 | 72 | candidate |
| 0.6414305 d | 8338 | 0.259 | 5.444 | 70 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-14 b subtracted; 3,224 points over 79.9089 d, white noise 1418 ppm; periods 0.5 to 39.954 d; the periodogram's noise floor is SNR 5.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.49478 d | 10910 | 3.8 | 21.34 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.6σ; odd/even depths differ by 11.9σ (440 and 12710 ppm): an eclipsing binary at 58.9896 d?) |
| 14.75821 d | 12180 | 2.38 | 19.16 | 3 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 9.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 7.5σ (3349 and 14764 ppm): an eclipsing binary at 29.5164 d?) |
| 13.08301 d | 7501 | 2.31 | 16.56 | 6 | alias (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 61.6; odd/even depths differ by 8.8σ; odd/even depths differ by 9.4σ (2419 and 10721 ppm): an eclipsing binary at 26.1660 d?) |
| 7.363088 d | 12540 | 0.804 | 14.85 | 0 |  (0 transits with data) |
| 6.155661 d | 2885 | 4.88 | 13.63 | 13 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 21.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.9σ; odd/even depths differ by 9.0σ (907 and 4692 ppm): an eclipsing binary at 12.3113 d?) |

![Periodogram, K2](figures/residual_k2.svg)

