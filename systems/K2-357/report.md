# K2-357

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 293459761 | 4 | 10 min, 2 min | 24,793 | 2459500 to 2460286 |
| K2 | ktwo211730267 | 1 | 29 min | 2,244 | 2458252 to 2458302 |

## K2-357 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 4.04 | 0.03496 +0.00112 −0.00125 | 88.89 +0.28 −0.25 | 0.528 +0.087 −0.111 | 27.17 +1.73 −1.52 | 4.076 +0.136 −0.120 | 1222 +80 −86 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2458271.463197 ± 0.003360, P 16.35167942 ± 4.6e-3 d; χ²ᵣ 3.149, scatter 5.461 min (median error 4.04 min). No flag.

![O − C of K2-357 b](figures/K2-357_b_oc.svg)

![K2-357 b folded, K2](figures/K2-357_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-357 b subtracted; 24,672 points over 785.369 d, white noise 4630 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.39634 d | 357200 | 0.649 | 101.2 | 0 | alias (0 transits with data) |
| 27.20028 d | 479100 | 6.76 | 99.83 | 0 | threshold (0 transits with data) |
| 29.25283 d | 269300 | 0.283 | 90.94 | 0 |  (0 transits with data) |
| 14.18771 d | 108300 | 0.222 | 77.45 | 2 | candidate (odd/even depths differ by 9.2σ (100261 and 126548 ppm): an eclipsing binary at 28.3754 d?; odd/even transits offset by 1.6 min (13.4σ): an eccentric eclipsing binary at 28.3754 d?) |
| 26.84057 d | 145500 | 0.275 | 69.05 | 1 | alias (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-357 b subtracted; 2,201 points over 50.7527 d, white noise 161.1 ppm; periods 0.5 to 25.376 d; the periodogram's noise floor is SNR 4.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.11935 d | 1940 | 0.797 | 10.86 | 0 |  (0 transits with data) |
| 12.08152 d | 897.5 | 1.35 | 10.67 | 2 | residue (single event: one transit carries 65% of the SNR²) |
| 14.03308 d | 1109 | 0.912 | 10.24 | 0 |  (0 transits with data) |
| 17.81517 d | 1464 | 1.41 | 10.2 | 1 |  (1 transit with data) |
| 18.11902 d | 934.9 | 1.42 | 9.624 | 2 | residue (single event: one transit carries 73% of the SNR²; odd/even depths differ by 6.6σ (42 and 1324 ppm): an eclipsing binary at 36.2380 d?) |

![Periodogram, K2](figures/residual_k2.svg)

