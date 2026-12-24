# K2-324

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 392817207 | 3 | 2 min | 46,213 | 2459527 to 2460286 |
| K2 | ktwo248639308 | 1 | 29 min | 3,480 | 2457906 to 2457985 |

## K2-324 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 5.05) | — | — | — | — | — | — | — | not run |
| K2 | 24 | 22 | 4.51 | 0.04516 +0.00113 −0.00106 | 88.77 +0.61 −0.49 | 0.317 +0.114 −0.152 | 14.86 +0.45 −0.52 | 1.666 +0.042 −0.039 | 2040 +103 −95 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.05; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 22 times over 0.2 yr; T0 2457941.768111 ± 0.000617, P 3.26215803 ± 1.0e-4 d; χ²ᵣ 0.6886, scatter 4.165 min (median error 4.51 min). No flag.

No period stands out in the O − C.

![O − C of K2-324 b](figures/K2-324_b_oc.svg)

![K2-324 b folded, K2](figures/K2-324_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-324 b subtracted; 46,055 points over 758.714 d, white noise 10510 ppm; periods 0.5 to 42.047 d; the periodogram's noise floor is SNR 4.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.027288 d | 3014 | 1.37 | 6 | 13 | candidate |
| 1.425556 d | 1829 | 1.01 | 5.852 | 46 | candidate |
| 3.567346 d | 3066 | 0.855 | 5.804 | 19 | unstable |
| 2.916397 d | 3162 | 0.643 | 5.724 | 23 | unstable |
| 0.9728423 d | 2400 | 0.366 | 5.577 | 67 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-324 b subtracted; 3,401 points over 79.6024 d, white noise 347.8 ppm; periods 0.5 to 39.801 d; the periodogram's noise floor is SNR 7.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5929497 d | 228.1 | 0.744 | 5.6 | 0 |  (0 transits with data) |
| 0.5723444 d | 158.7 | 1.34 | 4.875 | 72 | variability (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 29.7σ; another planet's transit or a gap's edge?)) |
| 0.6742428 d | 983.9 | 0.49 | 4.775 | 0 |  (0 transits with data) |
| 0.7558965 d | 231.6 | 0.742 | 4.567 | 0 |  (0 transits with data) |
| 0.6538064 d | 892.4 | 0.49 | 4.353 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
