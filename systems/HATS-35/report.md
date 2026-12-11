# HATS-35

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 339522221 | 7 | 30 min, 2 min | 91,699 | 2458655 to 2461205 |

## HATS-35 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 86 | 85 | 1.42 | 0.10643 +0.00047 −0.00047 | 88.65 +0.92 −1.18 | 0.117 +0.099 −0.080 | 4.98 +0.03 −0.07 | 3.099 +0.012 −0.011 | 11327 +100 −100 | ok, 85 windows |

**All missions on one line:** 85 times over 7.0 yr; T0 2460745.810797 ± 0.000112, P 1.82100061 ± 2.8e-7 d; χ²ᵣ 1.049, scatter 1.637 min (median error 1.42 min). No flag.

No period stands out in the O − C.

Period change (not significant): 16.52 ± 25.2 ms/yr (ΔBIC 3.993).

![O − C of HATS-35 b](figures/HATS-35_b_oc.svg)

![HATS-35 b folded, TESS](figures/HATS-35_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-35 b subtracted; 91,240 points over 2549.48 d, white noise 3119 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.642533 d | 311.8 | 6.62 | 7.538 | 41 | residue |
| 1.821002 d | 218.5 | 5.73 | 6.928 | 86 | residue (inconsistent depths: χ²/dof 1.8; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (119 and 318 ppm): an eclipsing binary at 3.6420 d?) |
| 5.4706 d | 401 | 4.94 | 6.741 | 28 | candidate |
| 85.85882 d | 1076 | 8.48 | 6.344 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 21.87395 d | 591.5 | 7.21 | 6.287 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

