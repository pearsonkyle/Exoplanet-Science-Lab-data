# K2-124

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 197221381 | 4 | 2 min | 62,708 | 2459500 to 2460286 |
| K2 | ktwo212154564 | 3 | 29 min, 59 s | 189,488 | 2457140 to 2458302 |

## K2-124 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 7.74) | — | 0.41400 +0.24262 −0.20482 | 87.15 +0.52 −0.58 | 1.293 +0.256 −0.232 | 26.02 +1.27 −1.20 | 1.097 +0.072 −0.064 | 171393 +259756 −127640 | ok, 15 windows |
| K2 | 32 | 31 | 2.57 | 0.07294 +0.00100 −0.00108 | 88.66 +0.15 −0.14 | 0.640 +0.039 −0.048 | 26.49 +1.14 −1.07 | 1.649 +0.024 −0.021 | 5320 +147 −157 | ok, 31 windows |

TESS: too shallow to time transit by transit; all 18 transits folded at one period: T0 2459893.63843 ± 0.00107, P 6.4136063 ± 0.0000302 d, 9150 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 31 times over 3.2 yr; T0 2458052.923787 ± 0.000391, P 6.41367602 ± 6.7e-6 d; χ²ᵣ 1.883, scatter 6.666 min (median error 2.57 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5884 ± 2420 ms/yr (ΔBIC -7.709).

![O − C of K2-124 b](figures/K2-124_b_oc.svg)

**Transits and velocities in one fit** (17 velocities: Gaia RVS, 17): the sets are too coarse for this planet: K < 71350 m/s, mass < 635.9 M Jup (95%); the velocities vary far beyond what the planet can cause (another star, or the sets' own noise), e held.

![K2-124 b folded, TESS](figures/K2-124_b_tess_fold.svg)

![K2-124 b folded, K2](figures/K2-124_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-124 b subtracted; 62,493 points over 785.184 d, white noise 19570 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.56008 d | 15850 | 0.628 | 6.139 | 4 | candidate (single event: one transit carries 51% of the SNR²) |
| 3.263996 d | 7317 | 0.358 | 5.784 | 29 | candidate |
| 7.484575 d | 9358 | 0.471 | 5.582 | 12 | candidate |
| 1.05945 d | 5115 | 0.228 | 5.502 | 83 | candidate |
| 4.785803 d | 3102 | 3.2 | 5.482 | 16 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-124 b subtracted; 188,742 points over 1162.71 d, white noise 3407 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.04671 d | 7608 | 2.43 | 20.62 | 2 | threshold (single event: one transit carries 65% of the SNR²) |
| 76.55027 d | 11100 | 0.945 | 19.44 | 2 | candidate (single event: one transit carries 58% of the SNR²; secondary eclipse at phase 0.509, 56% of the transit's depth (SNR 14.5): a companion that bright is a star (eclipsing binary)) |
| 48.02342 d | 4679 | 2.34 | 16.17 | 4 | candidate (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 56.7; odd/even depths differ by 12.8σ; odd/even depths differ by 12.3σ (714 and 7763 ppm): an eclipsing binary at 96.0468 d?) |
| 64.03301 d | 4227 | 2.47 | 15.89 | 4 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 57.5) |
| 99.61817 d | 5235 | 2.43 | 15.8 | 3 | alias (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 47.6; odd/even depths differ by 8.6σ; odd/even depths differ by 8.6σ (6999 and 645 ppm): an eclipsing binary at 199.2363 d?) |

![Periodogram, K2](figures/residual_k2.svg)

