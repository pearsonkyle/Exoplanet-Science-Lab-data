# HD 224018

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 248608315 | 3 | 2 min, 3 min | 35,680 | 2459448 to 2460828 |
| K2 | ktwo246214735 | 1 | 29 min | 3,221 | 2457738 to 2457817 |

## HD 224018 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 7.32 | 0.01965 +0.00093 −0.00099 | 89.69 +0.21 −0.21 | 0.220 +0.151 −0.148 | 40.42 +1.32 −1.17 | 6.896 +0.305 −0.221 | 386 +37 −38 | ok, 2 windows |
| K2 | 3 | 3 | 4.97 | 0.01932 +0.00038 −0.00041 | 89.72 +0.20 −0.18 | 0.206 +0.119 −0.146 | 40.61 +0.91 −1.07 | 6.947 +0.111 −0.112 | 373 +15 −16 | ok, 3 windows |

**All missions on one line:** 5 times over 8.4 yr; T0 2458509.685735 ± 0.001650, P 36.57647687 ± 5.0e-5 d; χ²ᵣ 0.2739, scatter 5.12 min (median error 5.71 min). No flag.

![O − C of HD 224018 c](figures/HD_224018_c_oc.svg)

![HD 224018 c folded, TESS](figures/HD_224018_c_tess_fold.svg)

![HD 224018 c folded, K2](figures/HD_224018_c_k2_fold.svg)

## HD 224018 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.17) | — | — | — | — | — | — | — | not run |
| K2 | 1 | 1 | 5.93 | 0.01967 +0.00042 −0.00042 | 89.93 +0.05 −0.06 | 0.111 +0.103 −0.079 | 95.22 +1.55 −2.00 | 11.366 +0.176 −0.135 | 387 +17 −16 | ok, 1 window |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.17; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

![HD 224018 d folded, K2](figures/HD_224018_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 224018 b, HD 224018 c, HD 224018 d subtracted; 35,501 points over 1380.68 d, white noise 657.1 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.46481 d | 820.1 | 1.42 | 8.851 | 2 | unstable (single event: one transit carries 56% of the SNR²) |
| 29.91707 d | 820.1 | 1.42 | 8.847 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 25.40129 d | 820 | 1.42 | 8.845 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 37.39634 d | 819.8 | 1.42 | 8.834 | 2 | residue (single event: one transit carries 57% of the SNR²) |
| 32.05401 d | 819.8 | 1.42 | 8.834 | 2 | alias (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HD 224018 b, HD 224018 c, HD 224018 d subtracted; 3,130 points over 78.8054 d, white noise 47.26 ppm; periods 0.5 to 39.403 d; the periodogram's noise floor is SNR 8.51. Listed: 19.9708 d (616.1 ppm, SNR 35.16, 3 transits); 7.997181 d (252.2 ppm, SNR 23.7, 8 transits); 5.710872 d (151 ppm, SNR 18.2, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.5606 d | 955.2 | 4.82 | 41.27 | 1 | residue (1 transit with data) |
| 35.91678 d | 1001 | 4.96 | 40.36 | 1 | residue (1 transit with data) |
| 19.9708 d | 616.1 | 3.34 | 35.16 | 3 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 302.7; odd/even depths differ by 22.1σ; odd/even depths differ by 22.2σ (25 and 874 ppm): an eclipsing binary at 39.9416 d?) |
| 25.59659 d | 811.7 | 3.32 | 34.09 | 1 | threshold (1 transit with data) |
| 20.70812 d | 605.1 | 4.87 | 33.67 | 3 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 279.2; odd/even depths differ by 23.4σ; odd/even depths differ by 23.5σ (88 and 950 ppm): an eclipsing binary at 41.4162 d?) |

![Periodogram, K2](figures/residual_k2.svg)

