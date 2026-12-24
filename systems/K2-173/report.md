# K2-173

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 242993844 | 5 | 2 min, 3 min | 61,571 | 2459448 to 2461062 |
| K2 | ktwo210512842 | 1 | 29 min | 3,047 | 2457062 to 2457133 |

## K2-173 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.98) | — | — | — | — | — | — | — | not run |
| K2 | 12 | 10 | 9.95 | 0.01853 +0.00057 −0.00057 | 89.33 +0.46 −0.63 | 0.179 +0.155 −0.122 | 14.99 +0.59 −0.54 | 2.967 +0.106 −0.097 | 343 +21 −21 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.98; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 0.2 yr; T0 2457090.615571 ± 0.003130, P 5.86982491 ± 9.1e-4 d; χ²ᵣ 2.667, scatter 29.62 min (median error 9.95 min). No flag.

No period stands out in the O − C.

![O − C of K2-173 b](figures/K2-173_b_oc.svg)

![K2-173 b folded, K2](figures/K2-173_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-173 b subtracted; 61,342 points over 1614.18 d, white noise 2465 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.505643 d | 1081 | 0.494 | 5.907 | 16 | unstable |
| 1.721443 d | 350.7 | 1.39 | 5.728 | 51 | candidate |
| 13.42327 d | 993.5 | 1.49 | 5.652 | 6 | alias |
| 1.51126 d | 740.9 | 0.273 | 5.601 | 56 | alias |
| 2.378667 d | 628.2 | 0.58 | 5.582 | 36 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-173 b subtracted; 2,958 points over 70.7143 d, white noise 92.5 ppm; periods 0.5 to 35.357 d; the periodogram's noise floor is SNR 7.47. Listed: 11.65147 d (699.5 ppm, SNR 31.49, 7 transits); 34.4386 d (879.6 ppm, SNR 20.79, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.65147 d | 699.5 | 5.58 | 31.49 | 7 | threshold (inconsistent depths: χ²/dof 128.1; odd/even transits offset by 84.0 min (7.4σ): an eccentric eclipsing binary at 23.3029 d?) |
| 34.4386 d | 879.6 | 5.6 | 20.79 | 2 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.7σ (709 and 1226 ppm): an eclipsing binary at 68.8772 d?) |
| 3.875019 d | 629.4 | 0.682 | 18.42 | 0 |  (0 transits with data) |
| 0.7760831 d | 88.36 | 0.881 | 7.086 | 0 |  (0 transits with data) |
| 0.5922942 d | 57.6 | 2.05 | 7.079 | 102 | variability (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 10.3) |

![Periodogram, K2](figures/residual_k2.svg)
