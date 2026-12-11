# K2-197

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 179032688 | 2 | 2 min | 27,077 | 2459553 to 2460799 |
| K2 | ktwo212735333 | 2 | 29 min | 6,378 | 2457218 to 2458247 |

## K2-197 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.92) | — | — | — | — | — | — | — | not run |
| K2 | 18 | 15 | 4.88 | 0.02427 +0.00033 −0.00034 | 89.60 +0.26 −0.27 | 0.129 +0.087 −0.084 | 18.62 +0.20 −0.22 | 3.478 +0.038 −0.044 | 589 +16 −16 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.92; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 15 times over 2.8 yr; T0 2457995.461018 ± 0.001230, P 8.35786906 ± 2.5e-5 d; χ²ᵣ 2.314, scatter 11.14 min (median error 4.88 min). No flag.

No period stands out in the O − C.

Period change (not significant): 8698 ± 33600 ms/yr (ΔBIC 2.553).

![O − C of K2-197 b](figures/K2-197_b_oc.svg)

![K2-197 b folded, K2](figures/K2-197_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-197 b subtracted; 26,944 points over 1245.67 d, white noise 2853 ppm; periods 0.5 to 25.507 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.60729 d | 1349 | 0.494 | 6.473 | 15 | candidate |
| 5.213246 d | 1631 | 0.609 | 6.385 | 8 | candidate |
| 11.70408 d | 1267 | 1.92 | 6.349 | 4 | candidate (single event: one transit carries 55% of the SNR²) |
| 3.488684 d | 847.3 | 1.28 | 6.037 | 13 | candidate |
| 7.80234 d | 1061 | 1.82 | 5.897 | 5 | unstable (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-197 b subtracted; 6,258 points over 1028.63 d, white noise 78.85 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.56949 d | 701.7 | 1.69 | 11.48 | 2 | residue (single event: one transit carries 77% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (498 and 878 ppm): an eclipsing binary at 107.1390 d?) |
| 38.90352 d | 1678 | 1.22 | 11.43 | 0 |  (0 transits with data) |
| 25.08731 d | 562.4 | 0.625 | 10.97 | 0 | residue (0 transits with data) |
| 0.9067224 d | 39.38 | 2.97 | 8.109 | 154 | threshold (inconsistent depths: χ²/dof 2.5) |
| 4.233184 d | 67.36 | 4.56 | 7.976 | 31 | threshold (inconsistent depths: χ²/dof 5.6) |

![Periodogram, K2](figures/residual_k2.svg)

