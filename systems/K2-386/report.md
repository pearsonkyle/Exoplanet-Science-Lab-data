# K2-386

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 376879052 | 2 | 2 min | 27,008 | 2459448 to 2459498 |
| K2 | ktwo220510874 | 1 | 29 min | 3,368 | 2457392 to 2457471 |

## K2-386 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| K2 | 11 | 10 | 6.54 | 0.02353 +0.00055 −0.00055 | 89.40 +0.42 −0.53 | 0.166 +0.142 −0.116 | 15.84 +0.41 −0.44 | 3.614 +0.087 −0.077 | 554 +26 −25 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 0.2 yr; T0 2457433.274400 ± 0.002510, P 7.47467583 ± 7.9e-4 d; χ²ᵣ 2.837, scatter 14.66 min (median error 6.54 min). No flag.

No period stands out in the O − C.

![O − C of K2-386 b](figures/K2-386_b_oc.svg)

![K2-386 b folded, K2](figures/K2-386_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-386 b subtracted; 26,909 points over 50.5951 d, white noise 4622 ppm; periods 0.5 to 25.298 d; the periodogram's noise floor is SNR 2.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.009479 d | 3993 | 0.517 | 6.071 | 4 | unstable |
| 0.5991396 d | 1460 | 0.207 | 5.609 | 64 | candidate |
| 4.377057 d | 2412 | 0.566 | 5.435 | 8 | candidate |
| 1.052331 d | 1306 | 0.429 | 5.344 | 35 | candidate |
| 15.57628 d | 1725 | 1.94 | 5.082 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-386 b subtracted; 3,292 points over 78.4579 d, white noise 116.6 ppm; periods 0.5 to 39.229 d; the periodogram's noise floor is SNR 3.77. Listed: 25.29718 d (576.6 ppm, SNR 11.63, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.29718 d | 576.6 | 1.45 | 11.63 | 3 | threshold (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 3, -5.7σ; another planet's transit or a gap's edge?)) |
| 22.57032 d | 580.1 | 1.39 | 10.37 | 2 | residue (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 0, -4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ) |
| 15.9547 d | 462.8 | 1.24 | 9.671 | 2 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 1, -3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ) |
| 8.58723 d | 457.6 | 0.729 | 9.065 | 0 |  (0 transits with data) |
| 12.64833 d | 322.4 | 1.45 | 8.758 | 5 | residue (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 25.4; odd/even depths differ by 7.5σ; odd/even depths differ by 7.2σ (45 and 577 ppm): an eclipsing binary at 25.2967 d?) |

![Periodogram, K2](figures/residual_k2.svg)

