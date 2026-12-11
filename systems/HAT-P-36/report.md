# HAT-P-36

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 373693175 | 3 | 2 min | 41,026 | 2458900 to 2460395 |

## HAT-P-36 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | 43 | 0.715 | 0.12257 +0.00055 −0.00048 | 88.92 +0.73 −0.96 | 0.088 +0.077 −0.059 | 4.89 +0.03 −0.04 | 2.225 +0.008 −0.008 | 15024 +136 −119 | ok, 43 windows |

**All missions on one line:** 43 times over 4.1 yr; T0 2459541.912871 ± 0.000076, P 1.32734714 ± 1.7e-7 d; χ²ᵣ 0.9161, scatter 0.6929 min (median error 0.715 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1.846 ± 25.4 ms/yr (ΔBIC 3.756).

![O − C of HAT-P-36 b](figures/HAT-P-36_b_oc.svg)

![HAT-P-36 b folded, TESS](figures/HAT-P-36_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-36 b subtracted; 40,853 points over 1494.37 d, white noise 2421 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 4.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.49866 d | 1750 | 1.32 | 5.549 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 1.724355 d | 649.8 | 0.72 | 5.129 | 33 | unstable |
| 7.153175 d | 910.6 | 1.16 | 4.935 | 10 | candidate |
| 2.268908 d | 558.1 | 1.22 | 4.753 | 24 | candidate |
| 2.435827 d | 551.1 | 1.18 | 4.641 | 24 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

