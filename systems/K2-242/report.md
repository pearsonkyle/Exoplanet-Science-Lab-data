# K2-242

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 152701771 | 3 | 2 min | 41,763 | 2459282 to 2460799 |
| K2 | ktwo201102594 | 1 | 29 min | 2,375 | 2457583 to 2457652 |

## K2-242 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.34) | — | — | — | — | — | — | — | not run |
| K2 | 9 | 7 | 4.41 | 0.06652 +0.00208 −0.00213 | 89.43 +0.38 −0.28 | 0.287 +0.134 −0.189 | 28.77 +0.76 −0.75 | 1.766 +0.061 −0.064 | 4425 +281 −279 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.34; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.2 yr; T0 2457631.842335 ± 0.001730, P 6.51379557 ± 5.5e-4 d; χ²ᵣ 2.052, scatter 6.07 min (median error 4.41 min). No flag.

![O − C of K2-242 b](figures/K2-242_b_oc.svg)

![K2-242 b folded, K2](figures/K2-242_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-242 b subtracted; 41,583 points over 1516.66 d, white noise 17760 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 5.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.26429 d | 19680 | 0.538 | 6.845 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 11.67448 d | 6336 | 2.48 | 6.619 | 6 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 129, 3.9σ; another planet's transit or a gap's edge?)) |
| 3.964931 d | 8341 | 0.451 | 6.098 | 16 | candidate |
| 3.766314 d | 4358 | 1.46 | 6.021 | 17 | candidate |
| 4.666332 d | 3471 | 3.05 | 5.971 | 13 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 325, 5.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-242 b subtracted; 2,307 points over 69.0389 d, white noise 834.5 ppm; periods 0.5 to 30.216 d; the periodogram's noise floor is SNR 5.22. Listed: 23.07872 d (11690 ppm, SNR 23.5, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.07872 d | 11690 | 2.27 | 23.5 | 2 | threshold (single event: one transit carries 59% of the SNR²) |
| 15.77653 d | 11970 | 2.17 | 17.94 | 1 | alias (1 transit with data) |
| 11.5475 d | 5691 | 2.42 | 16.17 | 4 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 91.2; odd/even depths differ by 16.5σ; odd/even depths differ by 15.6σ (11778 and 891 ppm): an eclipsing binary at 23.0950 d?) |
| 7.69568 d | 5453 | 1.33 | 15.34 | 5 | alias (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 62.0) |
| 5.777044 d | 5578 | 0.718 | 13.41 | 0 | unstable (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
