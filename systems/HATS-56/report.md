# HATS-56

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272213425 | 7 | 30 min, 2 min | 99,253 | 2458569 to 2461125 |

## HATS-56 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | 37 | 2.23 | 0.08029 +0.00037 −0.00038 | 83.37 +0.20 −0.20 | 0.695 +0.011 −0.012 | 6.02 +0.09 −0.08 | 4.584 +0.025 −0.025 | 6446 +60 −61 | ok, 37 windows |

**All missions on one line:** 37 times over 7.0 yr; T0 2460417.459760 ± 0.000279, P 4.32475930 ± 1.5e-6 d; χ²ᵣ 1.134, scatter 2.66 min (median error 2.23 min). No flag.

No period stands out in the O − C.

Period change (not significant): 32.07 ± 140 ms/yr (ΔBIC 3.551).

![O − C of HATS-56 b](figures/HATS-56_b_oc.svg)

![HATS-56 b folded, TESS](figures/HATS-56_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-56 b subtracted; 98,811 points over 2555.86 d, white noise 2099 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 48.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.036335 d | 7639 | 0.296 | 49.24 | 28 | residue (odd/even depths differ by 40.8σ (441 and 13141 ppm): an eclipsing binary at 10.0727 d?) |
| 4.782393 d | 7372 | 0.292 | 48.27 | 28 | residue (odd/even depths differ by 42.7σ (449 and 13529 ppm): an eclipsing binary at 9.5648 d?) |
| 4.9056 d | 7176 | 0.294 | 47.22 | 28 | residue (odd/even depths differ by 36.1σ (196 and 11507 ppm): an eclipsing binary at 9.8112 d?) |
| 5.226947 d | 7166 | 0.3 | 46.69 | 26 | residue (odd/even depths differ by 44.4σ (433 and 14019 ppm): an eclipsing binary at 10.4539 d?) |
| 4.843918 d | 7026 | 0.293 | 46.6 | 28 | residue (odd/even depths differ by 38.5σ (455 and 12153 ppm): an eclipsing binary at 9.6878 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
