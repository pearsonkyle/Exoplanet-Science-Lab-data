# HD 89345

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350020859 | 3 | 2 min, 3 min | 34,539 | 2459527 to 2461063 |
| K2 | ktwo248777106 | 1 | 59 s | 114,720 | 2457906 to 2457985 |

## HD 89345 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 2.17 | 0.03801 +0.00042 −0.00041 | 87.24 +0.21 −0.21 | 0.641 +0.028 −0.031 | 13.30 +0.40 −0.45 | 5.706 +0.046 −0.048 | 1445 +32 −31 | ok, 4 windows |
| K2 | 7 | 7 | 1.12 | 0.03954 +0.00033 −0.00031 | 87.31 +0.17 −0.18 | 0.630 +0.025 −0.024 | 13.38 +0.32 −0.35 | 5.735 +0.029 −0.027 | 1563 +26 −24 | ok, not converged, 7 windows |

K2 fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 11 times over 4.5 yr; T0 2458220.978395 ± 0.000379, P 11.81439161 ± 7.3e-6 d; χ²ᵣ 2.137, scatter 2.413 min (median error 1.34 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1346 ± 8120 ms/yr (ΔBIC 2.339).

![O − C of HD 89345 b](figures/HD_89345_b_oc.svg)

![HD 89345 b folded, TESS](figures/HD_89345_b_tess_fold.svg)

![HD 89345 b folded, K2](figures/HD_89345_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 89345 b subtracted; 34,418 points over 1536.25 d, white noise 575.8 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.01039 d | 216.1 | 1.71 | 5.167 | 6 | alias |
| 5.099235 d | 119.2 | 3.21 | 4.996 | 9 | candidate |
| 6.006941 d | 178.9 | 1.49 | 4.966 | 10 | candidate |
| 2.987321 d | 85.33 | 3.16 | 4.943 | 18 | alias |
| 3.975632 d | 133.1 | 1.82 | 4.801 | 13 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HD 89345 b subtracted; 114,408 points over 79.6377 d, white noise 129.6 ppm; periods 0.5 to 39.819 d; the periodogram's noise floor is SNR 3.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.35696 d | 451.5 | 2.38 | 13.7 | 3 | residue (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 2, 8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.3σ (116 and 626 ppm): an eclipsing binary at 64.7139 d?) |
| 38.65282 d | 509.9 | 2.77 | 13.02 | 2 | residue (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 1, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.9σ; odd/even depths differ by 8.9σ (860 and 163 ppm): an eclipsing binary at 77.3056 d?) |
| 33.56415 d | 452.3 | 2.65 | 12.58 | 3 | residue (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 54.8; odd/even depths differ by 9.5σ; odd/even depths differ by 9.7σ (761 and 44 ppm): an eclipsing binary at 67.1283 d?) |
| 29.4679 d | 378.6 | 3.02 | 12.01 | 3 | residue (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 57.1; odd/even depths differ by 8.3σ; odd/even depths differ by 7.5σ (65 and 563 ppm): an eclipsing binary at 58.9358 d?) |
| 27.58225 d | 365.1 | 2.95 | 11.55 | 3 | residue (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 61.1; odd/even depths differ by 8.3σ; odd/even depths differ by 8.0σ (13 and 550 ppm): an eclipsing binary at 55.1645 d?) |

![Periodogram, K2](figures/residual_k2.svg)

