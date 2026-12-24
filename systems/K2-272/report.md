# K2-272

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 46259692 | 4 | 2 min | 62,567 | 2459500 to 2460286 |
| K2 | ktwo211816003 | 3 | 29 min | 9,107 | 2457140 to 2458302 |

## K2-272 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| K2 | 15 | 15 | 4.82 | 0.03378 +0.00072 −0.00079 | 89.18 +0.26 −0.22 | 0.413 +0.088 −0.118 | 28.85 +1.24 −1.27 | 3.625 +0.071 −0.063 | 1141 +49 −52 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 15 times over 3.2 yr; T0 2457751.911212 ± 0.001900, P 14.45370368 ± 5.4e-5 d; χ²ᵣ 5.1, scatter 19.27 min (median error 4.82 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 9126 ± 28300 ms/yr (ΔBIC 2.177).

![O − C of K2-272 b](figures/K2-272_b_oc.svg)

![K2-272 b folded, K2](figures/K2-272_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-272 b subtracted; 62,366 points over 785.18 d, white noise 8198 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.1102 d | 3920 | 3.79 | 9.043 | 4 | unstable (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 18.6; odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (7589 and 2748 ppm): an eclipsing binary at 26.2204 d?) |
| 57.27922 d | 5485 | 3.38 | 8 | 2 | untested (single event: one transit carries 84% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (3373 and 7599 ppm): an eclipsing binary at 114.5584 d?) |
| 15.19641 d | 2843 | 3.1 | 7.221 | 6 | unstable (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 1, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (4893 and 1871 ppm): an eclipsing binary at 30.3928 d?) |
| 23.06688 d | 2890 | 4.21 | 7.077 | 4 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 1, 5.1σ; another planet's transit or a gap's edge?)) |
| 20.79381 d | 3031 | 3.72 | 6.885 | 4 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 1, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.8σ (7608 and 1741 ppm): an eclipsing binary at 41.5876 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-272 b subtracted; 8,955 points over 1162.71 d, white noise 173.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.42. Listed: 96.34217 d (1067 ppm, SNR 17.57, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.52468 d | 3376 | 3.26 | 35.33 | 1 | threshold (1 transit with data) |
| 99.42043 d | 2809 | 2.42 | 34.11 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 9, -8.9σ; another planet's transit or a gap's edge?)) |
| 79.92361 d | 2798 | 2.48 | 30.96 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -12.2σ; another planet's transit or a gap's edge?)) |
| 59.00336 d | 2742 | 2.55 | 30.73 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -13.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.1σ) |
| 90.6037 d | 2009 | 2.37 | 25.97 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -16.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)
