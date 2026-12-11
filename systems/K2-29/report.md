# K2-29

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 56399553 | 4 | 2 min | 61,727 | 2459474 to 2460259 |
| K2 | ktwo211089792 | 1 | 29 min | 3,056 | 2457062 to 2457133 |

## K2-29 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | 26 | 0.694 | 0.14488 +0.00080 −0.00085 | 86.56 +0.12 −0.11 | 0.596 +0.014 −0.016 | 10.46 +0.10 −0.11 | 2.221 +0.011 −0.010 | 20989 +232 −244 | ok, 26 windows |
| K2 | 21 | 21 | 1.05 | 0.13233 +0.00183 −0.00163 | 86.94 +0.19 −0.21 | 0.534 +0.030 −0.028 | 10.54 +0.15 −0.14 | 2.249 +0.020 −0.020 | 17512 +488 −428 | ok, 21 windows |

**All missions on one line:** 47 times over 8.7 yr; T0 2459065.355540 ± 0.000144, P 3.25883461 ± 3.6e-7 d; χ²ᵣ 3.211, scatter 5.308 min (median error 0.729 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 4.955 ± 37 ms/yr (ΔBIC 3.793).

![O − C of K2-29 b](figures/K2-29_b_oc.svg)

![K2-29 b folded, TESS](figures/K2-29_b_tess_fold.svg)

![K2-29 b folded, K2](figures/K2-29_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-29 b subtracted; 61,491 points over 785.195 d, white noise 2636 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.94298 d | 1802 | 1.22 | 6.942 | 5 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 13.6; odd/even depths differ by 5.0σ; odd/even depths differ by 4.9σ (454 and 3013 ppm): an eclipsing binary at 39.8860 d?) |
| 9.971797 d | 1357 | 0.718 | 6.353 | 11 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 5, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (2161 and 795 ppm): an eclipsing binary at 19.9436 d?) |
| 16.0015 d | 1285 | 1.3 | 6.212 | 7 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 3, 4.4σ; another planet's transit or a gap's edge?)) |
| 15.55611 d | 1594 | 1.28 | 5.904 | 4 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 20.90444 d | 1313 | 1.57 | 5.788 | 5 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-29 b subtracted; 2,990 points over 70.4284 d, white noise 249.2 ppm; periods 0.5 to 35.214 d; the periodogram's noise floor is SNR 7.32. Listed: 18.7479 d (7404 ppm, SNR 25.49, 2 transits); 6.744709 d (2954 ppm, SNR 17.44, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.59243 d | 7883 | 1.24 | 27.15 | 1 | threshold (1 transit with data) |
| 25.47106 d | 16750 | 1.64 | 26.59 | 0 | residue (0 transits with data) |
| 18.7479 d | 7404 | 1.9 | 25.49 | 2 | threshold (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 1, -14.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.2σ; odd/even depths differ by 18.7σ (-67 and 11343 ppm): an eclipsing binary at 37.4958 d?) |
| 24.45194 d | 8105 | 1.26 | 25.46 | 1 | residue (1 transit with data) |
| 19.60193 d | 7108 | 1.78 | 22.8 | 2 | residue (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 2, 16.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.7σ) |

![Periodogram, K2](figures/residual_k2.svg)

