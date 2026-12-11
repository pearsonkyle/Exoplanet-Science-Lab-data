# HAT-P-56

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 84339983 | 6 | 2 min, 3 min | 79,315 | 2459474 to 2461063 |
| K2 | ktwo202126852 | 1 | 29 min | 1,535 | 2456769 to 2456805 |

## HAT-P-56 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | 38 | 1.51 | 0.10555 +0.00101 −0.00105 | 82.65 +0.27 −0.23 | 0.855 +0.011 −0.013 | 6.68 +0.16 −0.12 | 2.257 +0.020 −0.019 | 11141 +215 −221 | ok, 38 windows |
| K2 | 13 | 13 | 0.963 | 0.10582 +0.00122 −0.00140 | 82.20 +0.31 −0.26 | 0.873 +0.011 −0.014 | 6.43 +0.17 −0.13 | 2.275 +0.029 −0.026 | 11199 +260 −294 | ok, 13 windows |

**All missions on one line:** 51 times over 11.7 yr; T0 2457876.468011 ± 0.000105, P 2.79082530 ± 2.0e-7 d; χ²ᵣ 1.111, scatter 2.782 min (median error 1.47 min). No flag.

No period stands out in the O − C.

Period change (not significant): 16.57 ± 21.3 ms/yr (ΔBIC 3.258).

![O − C of HAT-P-56 b](figures/HAT-P-56_b_oc.svg)

![HAT-P-56 b folded, TESS](figures/HAT-P-56_b_tess_fold.svg)

![HAT-P-56 b folded, K2](figures/HAT-P-56_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-56 b subtracted; 78,997 points over 1588.54 d, white noise 2297 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 30.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.70044 d | 13260 | 11.7 | 46.23 | 1 |  (1 transit with data) |
| 70.34572 d | 10060 | 15.1 | 46.2 | 1 |  (1 transit with data; odd/even depths differ by 19.3σ (1309 and 10085 ppm): an eclipsing binary at 140.6914 d?) |
| 64.48357 d | 10060 | 15.1 | 46.2 | 1 |  (1 transit with data) |
| 59.5233 d | 10060 | 15.1 | 46.2 | 1 |  (1 transit with data; odd/even depths differ by 19.3σ (1309 and 10085 ppm): an eclipsing binary at 119.0466 d?) |
| 55.27163 d | 10060 | 15.1 | 46.2 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HAT-P-56 b subtracted; 1,495 points over 36.164 d, white noise 133.8 ppm; periods 0.5 to 18.082 d; the periodogram's noise floor is SNR 7.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.31842 d | 5199 | 2.5 | 26.55 | 1 | residue (1 transit with data; odd/even depths differ by 14.4σ (124 and 5283 ppm): an eclipsing binary at 32.6368 d?) |
| 16.5641 d | 4599 | 1.29 | 23.81 | 1 |  (1 transit with data) |
| 10.98623 d | 3939 | 1.32 | 20.74 | 1 |  (1 transit with data) |
| 9.538839 d | 3042 | 1.76 | 20.39 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -13.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.6σ; odd/even depths differ by 20.1σ (226 and 5667 ppm): an eclipsing binary at 19.0777 d?) |
| 12.92655 d | 2950 | 3.07 | 20.36 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -11.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

