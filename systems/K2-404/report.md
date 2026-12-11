# K2-404

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 61312205 | 3 | 2 min | 47,266 | 2459527 to 2460286 |
| K2 | ktwo248861279 | 1 | 29 min | 3,412 | 2457906 to 2457985 |

## K2-404 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.07) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 5 | 4.15 | 0.04316 +0.00099 −0.00108 | 89.18 +0.13 −0.11 | 0.500 +0.053 −0.069 | 34.83 +1.12 −1.02 | 2.633 +0.069 −0.059 | 1863 +87 −92 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.07; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 0.2 yr; T0 2457957.180098 ± 0.001130, P 13.11308920 ± 7.0e-4 d; χ²ᵣ 0.4789, scatter 2.16 min (median error 4.15 min). No flag.

![O − C of K2-404 b](figures/K2-404_b_oc.svg)

![K2-404 b folded, K2](figures/K2-404_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-404 b subtracted; 47,107 points over 758.934 d, white noise 6330 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.75298 d | 4288 | 1.93 | 6.513 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 11.33392 d | 2520 | 1.99 | 6.512 | 6 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 2, 3.7σ; another planet's transit or a gap's edge?)) |
| 14.12625 d | 4297 | 2.32 | 6.304 | 2 | alias (single event: one transit carries 86% of the SNR²) |
| 5.666935 d | 1794 | 2.01 | 6.297 | 11 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 4, 4.5σ; another planet's transit or a gap's edge?)) |
| 16.96529 d | 2569 | 2.1 | 6.18 | 5 | candidate (single event: one transit carries 70% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-404 b subtracted; 3,312 points over 79.582 d, white noise 217.2 ppm; periods 0.5 to 39.791 d; the periodogram's noise floor is SNR 5.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.60145 d | 2788 | 5.9 | 31.11 | 1 |  (1 transit with data) |
| 37.91296 d | 2797 | 5.82 | 30.91 | 1 | alias (1 transit with data; odd/even depths differ by 11.0σ (2786 and 347 ppm): an eclipsing binary at 75.8259 d?) |
| 36.89586 d | 3054 | 4.75 | 28.19 | 1 | alias (1 transit with data; odd/even depths differ by 13.7σ (3094 and 131 ppm): an eclipsing binary at 73.7917 d?) |
| 27.6948 d | 3122 | 4.02 | 25.31 | 1 |  (1 transit with data) |
| 34.09555 d | 1890 | 5.46 | 19.39 | 1 | threshold (1 transit with data; odd/even depths differ by 10.1σ (1886 and 297 ppm): an eclipsing binary at 68.1911 d?) |

![Periodogram, K2](figures/residual_k2.svg)

