# K2-107

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo216468514 | 1 | 29 min | 3,295 | 2457302 to 2457383 |

## K2-107 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 22 | 22 | 0.603 | 0.08352 +0.00040 −0.00040 | 82.13 +0.20 −0.19 | 0.797 +0.008 −0.009 | 5.83 +0.09 −0.08 | 3.227 +0.013 −0.014 | 6976 +67 −67 | ok, 22 windows |

**All missions on one line:** 22 times over 0.2 yr; T0 2457337.663754 ± 0.000089, P 3.31392954 ± 1.3e-5 d; χ²ᵣ 1.022, scatter 0.8562 min (median error 0.603 min). No flag.

No period stands out in the O − C.

![O − C of K2-107 b](figures/K2-107_b_oc.svg)

![K2-107 b folded, K2](figures/K2-107_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-107 b subtracted; 3,171 points over 81.2162 d, white noise 110.2 ppm; periods 0.5 to 40.608 d; the periodogram's noise floor is SNR 9.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.43154 d | 2024 | 7.85 | 48.49 | 1 | residue (1 transit with data) |
| 39.0708 d | 2150 | 6.55 | 47.64 | 1 | residue (1 transit with data) |
| 32.69871 d | 2190 | 6.42 | 47.43 | 1 | residue (1 transit with data; odd/even depths differ by 15.7σ (72 and 2168 ppm): an eclipsing binary at 65.3974 d?) |
| 34.88707 d | 2087 | 6.31 | 46.5 | 1 |  (1 transit with data) |
| 40.56768 d | 2041 | 6.1 | 45.85 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -11.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.9σ; odd/even depths differ by 27.0σ (99 and 2193 ppm): an eclipsing binary at 81.1354 d?) |

![Periodogram, K2](figures/residual_k2.svg)

