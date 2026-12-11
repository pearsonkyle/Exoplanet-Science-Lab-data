# K2-164

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 173090902 | 3 | 2 min | 47,242 | 2459527 to 2460285 |
| K2 | ktwo201460826 | 1 | 29 min | 3,528 | 2456810 to 2456890 |

## K2-164 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.58) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 4 | 34.9 | 0.01375 +0.00060 −0.00055 | 88.69 +0.90 −1.11 | 0.310 +0.209 −0.209 | 13.50 +0.93 −1.32 | 9.325 +0.489 −0.387 | 189 +17 −15 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.58; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.1 yr; T0 2456851.464334 ± 0.008950, P 17.38210138 ± 8.0e-3 d; χ²ᵣ 0.0465, scatter 4.971 min (median error 34.9 min). No flag.

![O − C of K2-164 b](figures/K2-164_b_oc.svg)

![K2-164 b folded, K2](figures/K2-164_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-164 b subtracted; 47,080 points over 758.926 d, white noise 1581 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 3.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.3202 d | 484.7 | 2.23 | 5.775 | 7 | candidate |
| 13.32266 d | 717.4 | 2.24 | 5.712 | 4 | candidate |
| 5.157561 d | 451.4 | 1.28 | 5.53 | 13 | candidate |
| 14.26037 d | 363.9 | 4.26 | 5.425 | 6 | candidate |
| 8.674354 d | 465.1 | 2.11 | 5.412 | 7 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-164 b subtracted; 3,486 points over 79.9292 d, white noise 80.69 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 2.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.85142 d | 109.4 | 7.71 | 5.073 | 4 | alias (odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (182 and 39 ppm): an eclipsing binary at 43.7028 d?) |
| 1.973406 d | 32.28 | 9.08 | 4.8 | 39 | candidate |
| 26.31905 d | 147.1 | 5.61 | 4.769 | 3 | alias (single event: one transit carries 53% of the SNR²) |
| 14.54016 d | 111.6 | 6.67 | 4.627 | 4 | candidate |
| 12.77491 d | 76.61 | 9.41 | 4.521 | 6 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

