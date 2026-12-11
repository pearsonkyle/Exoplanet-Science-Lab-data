# HATS-64

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 189625051 | 4 | 2 min | 63,552 | 2459256 to 2461074 |

## HATS-64 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | 19 | 4.45 | 0.07678 +0.00088 −0.00096 | 86.63 +0.97 −0.74 | 0.392 +0.069 −0.103 | 6.64 +0.25 −0.21 | 5.690 +0.053 −0.048 | 5895 +136 −147 | ok, 19 windows |

**All missions on one line:** 19 times over 5.0 yr; T0 2460268.455286 ± 0.000698, P 4.90890167 ± 5.3e-6 d; χ²ᵣ 0.8129, scatter 4.291 min (median error 4.45 min). No flag.

No period stands out in the O − C.

Period change (not significant): -127.5 ± 639 ms/yr (ΔBIC 2.905).

![O − C of HATS-64 b](figures/HATS-64_b_oc.svg)

![HATS-64 b folded, TESS](figures/HATS-64_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-64 b subtracted; 63,264 points over 1817.91 d, white noise 3906 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 5.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.09946 d | 2912 | 2.01 | 6.236 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 40.57483 d | 2866 | 2.01 | 6.212 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 36.0663 d | 2912 | 2.01 | 6.209 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 42.36605 d | 1927 | 2.37 | 6.021 | 3 | candidate |
| 21.6951 d | 1394 | 2.57 | 5.78 | 5 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

