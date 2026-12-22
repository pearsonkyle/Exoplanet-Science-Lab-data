# Kepler-855

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271431851 | 8 | 2 min | 149,183 | 2459391 to 2460559 |
| Kepler | kplr007832356 | 22 | 29 min, 59 s | 568,038 | 2455185 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 25.47 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 5.263 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 5.047 mmag (an upper bound).

## Kepler-855 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | folded (SNR 9.34) | — | 0.07056 +0.00357 −0.00382 | 88.55 +0.93 −0.91 | 0.287 +0.166 −0.181 | 11.24 +0.56 −0.50 | 5.469 +0.263 −0.256 | 4979 +517 −525 | ok, 27 windows |
| Kepler | 136 | 136 | 1.9 | 0.07523 +0.00038 −0.00039 | 87.53 +0.22 −0.20 | 0.477 +0.030 −0.034 | 11.05 +0.20 −0.19 | 5.265 +0.015 −0.016 | 5660 +58 −59 | ok, not converged, 136 windows |

TESS: too shallow to time transit by transit; all 30 transits folded at one period: T0 2459972.81504 ± 0.00536, P 7.8865901 ± 0.000125 d, 4800 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 47 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 136 times over 3.4 yr; T0 2455879.651511 ± 0.000178, P 7.88662985 ± 4.0e-6 d; χ²ᵣ 2.76, scatter 3.717 min (median error 1.9 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1284 ± 840 ms/yr (ΔBIC -1.542).

![O − C of Kepler-855 b](figures/Kepler-855_b_oc.svg)

**Velocities:** no velocities.

![Kepler-855 b folded, TESS](figures/Kepler-855_b_tess_fold.svg)

![Kepler-855 b folded, Kepler](figures/Kepler-855_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-855 b subtracted; 148,658 points over 1168.55 d, white noise 28160 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.45462 d | 12020 | 2.54 | 6.216 | 4 | alias |
| 57.62089 d | 7770 | 4.55 | 5.813 | 4 | alias |
| 92.19342 d | 11010 | 4.55 | 5.805 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 39.099 d | 7829 | 4.55 | 5.758 | 4 | candidate |
| 8.119029 d | 6575 | 1.01 | 5.626 | 27 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-855 b subtracted; 566,424 points over 1238.55 d, white noise 373.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.37157 d | 325.3 | 5.17 | 7.963 | 14 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 8.5) |
| 64.0543 d | 215 | 8.05 | 7.786 | 17 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 7.8) |
| 1.315919 d | 31.52 | 7.85 | 7.655 | 820 | alias (inconsistent depths: χ²/dof 1.9) |
| 91.35742 d | 376.6 | 3.88 | 7.572 | 13 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 8.8) |
| 6.409479 d | 86.1 | 4.99 | 7.265 | 170 | alias (inconsistent depths: χ²/dof 1.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-855 b subtracted; 715,366 points over 5373.79 d, white noise 1595 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.37877 d | 249.7 | 8.04 | 8.482 | 18 | candidate (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 7.0) |
| 74.90979 d | 181.9 | 13.3 | 8.369 | 18 | candidate (one transit deviates (epoch 14, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (76 and 311 ppm): an eclipsing binary at 149.8196 d?) |
| 64.05385 d | 213.9 | 8.05 | 8.259 | 21 | candidate (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 7.1) |
| 91.35877 d | 399.8 | 3.58 | 8.076 | 14 | alias (inconsistent depths: χ²/dof 8.4) |
| 32.40265 d | 138.6 | 8.56 | 7.697 | 42 | candidate (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 5.3; odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (85 and 193 ppm): an eclipsing binary at 64.8053 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

