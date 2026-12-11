# HATS-16

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 77044471 | 6 | 2 min | 85,847 | 2458354 to 2461291 |

## HATS-16 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | 45 | 4.32 | 0.10898 +0.00128 −0.00139 | 84.62 +0.55 −0.55 | 0.665 +0.037 −0.042 | 7.08 +0.33 −0.29 | 2.588 +0.047 −0.042 | 11877 +281 −300 | ok, 45 windows |

**All missions on one line:** 45 times over 8.0 yr; T0 2459986.808133 ± 0.000476, P 2.68650298 ± 1.1e-6 d; χ²ᵣ 1.302, scatter 4.668 min (median error 4.32 min). No flag.

No period stands out in the O − C.

Period change (not significant): -112.1 ± 106 ms/yr (ΔBIC 2.336).

![O − C of HATS-16 b](figures/HATS-16_b_oc.svg)

![HATS-16 b folded, TESS](figures/HATS-16_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-16 b subtracted; 85,103 points over 2936.62 d, white noise 7878 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 6.42. Listed: 82.85952 d (5639 ppm, SNR 9.823, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.85952 d | 5639 | 5.56 | 9.823 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 67.32336 d | 5635 | 5.56 | 9.821 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 56.69336 d | 5632 | 5.56 | 9.82 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 48.96244 d | 5630 | 5.56 | 9.819 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 43.08587 d | 5640 | 3.95 | 9.314 | 3 | alias (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

