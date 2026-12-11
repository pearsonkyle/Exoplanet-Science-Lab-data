# HATS-50

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 301031110 | 1 | 2 min | 15,541 | 2460803 to 2460828 |

## HATS-50 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 6 | 5.2 | 0.10350 +0.00312 −0.00276 | 88.22 +1.05 −0.90 | 0.306 +0.133 −0.176 | 9.81 +0.40 −0.45 | 3.163 +0.077 −0.074 | 10713 +655 −563 | ok, 6 windows |

**All missions on one line:** 6 times over 0.1 yr; T0 2460818.763112 ± 0.001470, P 3.83017567 ± 8.2e-4 d; χ²ᵣ 0.7171, scatter 4.33 min (median error 5.2 min). No flag.

![O − C of HATS-50 b](figures/HATS-50_b_oc.svg)

![HATS-50 b folded, TESS](figures/HATS-50_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-50 b subtracted; 15,470 points over 24.9729 d, white noise 8904 ppm; periods 0.5 to 12.486 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.938196 d | 4460 | 0.435 | 5.199 | 11 | candidate |
| 3.877308 d | 5262 | 0.593 | 4.918 | 5 | residue |
| 3.416732 d | 4927 | 0.541 | 4.842 | 6 | unstable |
| 1.547799 d | 3756 | 0.392 | 4.799 | 14 | candidate |
| 1.518985 d | 3390 | 0.466 | 4.726 | 14 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

