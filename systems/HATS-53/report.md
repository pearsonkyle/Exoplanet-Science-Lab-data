# HATS-53

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 157266693 | 7 | 30 min, 2 min | 99,992 | 2458569 to 2461125 |

## HATS-53 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | 41 | 2.37 | 0.12795 +0.00108 −0.00106 | 89.29 +0.46 −0.60 | 0.116 +0.096 −0.076 | 9.43 +0.10 −0.14 | 3.508 +0.023 −0.024 | 16372 +276 −271 | ok, 41 windows |

**All missions on one line:** 41 times over 7.0 yr; T0 2460215.727194 ± 0.000260, P 3.85377746 ± 1.2e-6 d; χ²ᵣ 0.8122, scatter 2.12 min (median error 2.37 min). No flag.

No period stands out in the O − C.

Period change (not significant): -87.88 ± 121 ms/yr (ΔBIC 3.184).

![O − C of HATS-53 b](figures/HATS-53_b_oc.svg)

![HATS-53 b folded, TESS](figures/HATS-53_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-53 b subtracted; 99,590 points over 2555.54 d, white noise 6601 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 44.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.35591 d | 84030 | 2.48 | 76.57 | 1 | residue (1 transit with data; odd/even depths differ by 27.9σ (5963 and 84588 ppm): an eclipsing binary at 122.7118 d?) |
| 32.012 d | 84010 | 2.48 | 76.56 | 1 | residue (1 transit with data; odd/even depths differ by 37.0σ (3407 and 84734 ppm): an eclipsing binary at 64.0240 d?) |
| 79.03002 d | 86660 | 2.28 | 76.56 | 1 | residue (1 transit with data) |
| 52.68668 d | 86660 | 2.28 | 76.56 | 1 | residue (1 transit with data) |
| 43.37166 d | 86650 | 2.28 | 76.56 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

