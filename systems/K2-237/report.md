# K2-237

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 16288184 | 3 | 2 min | 47,613 | 2458628 to 2460800 |
| K2 | ktwo229426032 | 2 | 29 min | 2,915 | 2457656 to 2457730 |

## K2-237 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | 29 | 2.18 | 0.11745 +0.00104 −0.00105 | 88.53 +0.97 −1.20 | 0.153 +0.119 −0.101 | 6.17 +0.07 −0.14 | 2.919 +0.021 −0.020 | 13794 +245 −246 | ok, 29 windows |
| K2 | 29 | 29 | 0.555 | 0.11947 +0.00090 −0.00101 | 87.25 +1.22 −0.82 | 0.280 +0.074 −0.120 | 6.01 +0.15 −0.14 | 2.940 +0.014 −0.015 | 14274 +215 −240 | ok, 29 windows |

**All missions on one line:** 58 times over 8.6 yr; T0 2457817.823802 ± 0.000074, P 2.18053347 ± 3.0e-7 d; χ²ᵣ 1.771, scatter 1.724 min (median error 1.5 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 36.23 ± 29.7 ms/yr (ΔBIC 1.425).

![O − C of K2-237 b](figures/K2-237_b_oc.svg)

![K2-237 b folded, TESS](figures/K2-237_b_tess_fold.svg)

![K2-237 b folded, K2](figures/K2-237_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-237 b subtracted; 47,275 points over 2172.17 d, white noise 4587 ppm; periods 0.5 to 48.042 d; the periodogram's noise floor is SNR 16.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.2466 d | 44090 | 5.68 | 46.65 | 2 | untested (single event: one transit carries 72% of the SNR²) |
| 40.2192 d | 44090 | 5.68 | 46.65 | 2 | untested (single event: one transit carries 72% of the SNR²) |
| 36.19728 d | 44090 | 5.68 | 46.65 | 2 | threshold (single event: one transit carries 72% of the SNR²; odd/even depths differ by 4.3σ (5503 and 44424 ppm): an eclipsing binary at 72.3946 d?) |
| 27.14796 d | 44090 | 5.68 | 46.65 | 2 | threshold (single event: one transit carries 72% of the SNR²) |
| 28.20567 d | 44070 | 5.68 | 46.65 | 2 | threshold (single event: one transit carries 72% of the SNR²; odd/even depths differ by 3.0σ (46893 and 40791 ppm): an eclipsing binary at 56.4113 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-237 b subtracted; 2,822 points over 73.6768 d, white noise 142.2 ppm; periods 0.5 to 36.838 d; the periodogram's noise floor is SNR 5.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.4511 d | 15830 | 0.817 | 31.26 | 0 | threshold (0 transits with data) |
| 28.53236 d | 15620 | 0.874 | 31.25 | 0 | alias (0 transits with data) |
| 23.11083 d | 15470 | 1.05 | 30.46 | 0 | alias (0 transits with data) |
| 17.2418 d | 6182 | 0.867 | 26.73 | 0 | alias (0 transits with data) |
| 32.29435 d | 15650 | 1.41 | 26.68 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

