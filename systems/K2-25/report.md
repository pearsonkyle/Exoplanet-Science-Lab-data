# K2-25

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 434226736 | 4 | 2 min, 3 min | 47,375 | 2459500 to 2461062 |
| K2 | ktwo210490365 | 1 | 29 min | 3,221 | 2457062 to 2457133 |

## K2-25 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | folded (SNR 22) | — | 0.12334 +0.01998 −0.00769 | 87.63 +0.15 −0.19 | 0.875 +0.046 −0.030 | 21.14 +0.74 −0.70 | 0.885 +0.029 −0.030 | 15214 +5329 −1839 | ok, 20 windows |
| K2 | 5 | 5 | 2.07 | 0.09588 +0.01471 −0.00626 | 88.19 +1.21 −1.19 | 0.397 +0.271 −0.264 | 21.05 +0.72 −0.68 | 0.847 +0.057 −0.108 | 9194 +3037 −1160 | ok, 5 windows |

TESS: too shallow to time transit by transit; all 24 transits folded at one period: T0 2460282.31655 ± 0.000568, P 3.4845641 ± 0.00000439 d, 11900 ppm in the fold.

**All missions on one line:** 5 times over 0.1 yr; T0 2457100.909655 ± 0.000645, P 3.48459931 ± 1.5e-4 d; χ²ᵣ 0.1799, scatter 0.7013 min (median error 2.07 min). No flag.

![O − C of K2-25 b](figures/K2-25_b_oc.svg)

![K2-25 b folded, TESS](figures/K2-25_b_tess_fold.svg)

![K2-25 b folded, K2](figures/K2-25_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-25 b subtracted; 47,149 points over 1561.61 d, white noise 6547 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 6.34. Listed: 36.19899 d (27230 ppm, SNR 20.41, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.19899 d | 27230 | 2.94 | 20.41 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 12.2σ (29651 and 2592 ppm): an eclipsing binary at 72.3980 d?) |
| 34.38904 d | 27180 | 2.94 | 20.4 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -5.3σ; another planet's transit or a gap's edge?)) |
| 35.13803 d | 15860 | 3.56 | 17.08 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -9.0σ; another planet's transit or a gap's edge?)) |
| 36.81592 d | 16560 | 3.02 | 17.07 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 20, -9.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.3σ; odd/even depths differ by 13.0σ (29284 and 4003 ppm): an eclipsing binary at 73.6318 d?) |
| 41.33822 d | 14370 | 3 | 15.59 | 3 | untested (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 17, 10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.2σ; odd/even depths differ by 14.1σ (29379 and 2749 ppm): an eclipsing binary at 82.6764 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-25 b subtracted; 3,162 points over 70.7758 d, white noise 1008 ppm; periods 0.5 to 35.388 d; the periodogram's noise floor is SNR 3.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.79005 d | 27320 | 1.34 | 12.83 | 1 |  (1 transit with data) |
| 19.55769 d | 30700 | 0.66 | 11.97 | 0 |  (0 transits with data) |
| 33.26925 d | 26150 | 1.87 | 11.76 | 1 |  (1 transit with data) |
| 35.24254 d | 23130 | 2.67 | 10.87 | 1 |  (1 transit with data; odd/even depths differ by 5.4σ (25184 and 7495 ppm): an eclipsing binary at 70.4851 d?) |
| 16.16895 d | 11810 | 1.36 | 10.13 | 3 | residue (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 2, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ (5288 and 17394 ppm): an eclipsing binary at 32.3379 d?) |

![Periodogram, K2](figures/residual_k2.svg)
