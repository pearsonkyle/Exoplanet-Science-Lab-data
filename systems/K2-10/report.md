# K2-10

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 363573185 | 3 | 2 min | 47,328 | 2459527 to 2460285 |
| K2 | ktwo201577035 | 1 | 29 min | 3,482 | 2456810 to 2456890 |

## K2-10 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 6.04) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 4 | 4.08 | 0.03960 +0.00081 −0.00078 | 88.79 +0.13 −0.14 | 0.646 +0.041 −0.051 | 30.54 +1.36 −1.31 | 3.937 +0.077 −0.072 | 1568 +64 −61 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.2 yr; T0 2456858.189142 ± 0.001880, P 19.30559194 ± 1.8e-3 d; χ²ᵣ 2.255, scatter 3.423 min (median error 4.08 min). No flag.

![O − C of K2-10 b](figures/K2-10_b_oc.svg)

![K2-10 b folded, K2](figures/K2-10_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-10 b subtracted; 47,169 points over 758.923 d, white noise 2961 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.65573 d | 1754 | 1.16 | 5.811 | 4 | unstable (single event: one transit carries 52% of the SNR²) |
| 12.18982 d | 1424 | 1.05 | 5.653 | 6 | candidate |
| 13.7456 d | 1275 | 1.28 | 5.624 | 6 | candidate |
| 11.34536 d | 1938 | 0.558 | 5.607 | 6 | candidate |
| 1.108233 d | 702.6 | 0.43 | 5.557 | 58 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-10 b subtracted; 3,437 points over 79.9292 d, white noise 136.6 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 3.76. Listed: 29.1788 d (540.6 ppm, SNR 10.44, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.1788 d | 540.6 | 3.57 | 10.44 | 2 | threshold (single event: one transit carries 60% of the SNR²) |
| 35.62789 d | 433.7 | 3.82 | 9.243 | 2 | residue (single event: one transit carries 73% of the SNR²) |
| 32.99513 d | 432.5 | 1.58 | 7.766 | 3 | candidate |
| 19.45589 d | 365.7 | 2.01 | 7.537 | 3 | residue (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 1, -4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 9.606371 d | 351.9 | 0.887 | 7.443 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
