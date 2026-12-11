# K2-139

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo218916923 | 1 | 29 min | 3,173 | 2457302 to 2457383 |

## K2-139 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 3 | 3 | 0.945 | 0.09727 +0.00079 −0.00081 | 89.90 +0.07 −0.10 | 0.066 +0.070 −0.046 | 43.17 +0.39 −0.42 | 4.961 +0.042 −0.042 | 9462 +154 −157 | ok, 3 windows |

**All missions on one line:** 3 times over 0.2 yr; T0 2457354.199623 ± 0.000399, P 28.38343417 ± 4.5e-4 d; χ²ᵣ 0.1548, scatter 0.2695 min (median error 0.945 min). No flag.

![O − C of K2-139 b](figures/K2-139_b_oc.svg)

![K2-139 b folded, K2](figures/K2-139_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-139 b subtracted; 3,036 points over 81.1754 d, white noise 109.4 ppm; periods 0.5 to 39.481 d; the periodogram's noise floor is SNR 4.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.37873 d | 1517 | 1.03 | 12.04 | 2 | residue (single event: one transit carries 66% of the SNR²; odd/even depths differ by 3.2σ (2033 and 1222 ppm): an eclipsing binary at 56.7575 d?) |
| 22.80464 d | 643 | 6.43 | 10.85 | 3 | unstable (single event: one transit carries 53% of the SNR²) |
| 19.14873 d | 664.8 | 7.71 | 10.84 | 4 | candidate (single event: one transit carries 54% of the SNR²) |
| 14.18823 d | 988.3 | 0.833 | 10.82 | 0 |  (0 transits with data) |
| 25.06158 d | 1275 | 0.765 | 10.59 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

