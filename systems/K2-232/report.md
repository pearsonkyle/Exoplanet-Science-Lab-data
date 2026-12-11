# K2-232

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 68577662 | 4 | 2 min, 3 min | 48,297 | 2459474 to 2461062 |
| K2 | ktwo247098361 | 1 | 29 min | 3,520 | 2457821 to 2457901 |

## K2-232 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 6 | 0.528 | 0.08743 +0.00037 −0.00031 | 89.67 +0.23 −0.30 | 0.099 +0.087 −0.069 | 18.06 +0.09 −0.21 | 4.999 +0.015 −0.013 | 7644 +64 −55 | ok, 6 windows |
| K2 | 7 | 7 | 0.171 | 0.08821 +0.00038 −0.00023 | 89.55 +0.29 −0.28 | 0.133 +0.080 −0.086 | 17.95 +0.13 −0.23 | 5.020 +0.009 −0.008 | 7781 +67 −41 | ok, 7 windows |

**All missions on one line:** 13 times over 6.6 yr; T0 2457981.709589 ± 0.000081, P 11.16843837 ± 1.9e-6 d; χ²ᵣ 3.755, scatter 0.7241 min (median error 0.314 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 251.1 ± 309 ms/yr (ΔBIC 0.08814).

![O − C of K2-232 b](figures/K2-232_b_oc.svg)

![K2-232 b folded, TESS](figures/K2-232_b_tess_fold.svg)

![K2-232 b folded, K2](figures/K2-232_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-232 b subtracted; 48,092 points over 1587.62 d, white noise 719.9 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 5.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.006057 d | 578.5 | 0.258 | 5.993 | 11 | candidate |
| 15.40416 d | 150.8 | 7.02 | 5.607 | 5 | candidate |
| 4.64032 d | 193.4 | 1.46 | 5.399 | 16 | candidate |
| 3.952272 d | 228.2 | 0.774 | 5.374 | 19 | candidate |
| 11.67962 d | 193.9 | 3.2 | 5.335 | 7 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-232 b subtracted; 3,461 points over 80.4807 d, white noise 39.57 ppm; periods 0.5 to 40.24 d; the periodogram's noise floor is SNR 5.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.1681 d | 626.1 | 0.412 | 27.27 | 0 | residue (0 transits with data) |
| 5.584135 d | 703.9 | 0.189 | 24.5 | 0 |  (0 transits with data) |
| 37.15544 d | 646.4 | 2.26 | 22.8 | 1 |  (1 transit with data; odd/even depths differ by 16.5σ (648 and 18 ppm): an eclipsing binary at 74.3109 d?) |
| 33.69971 d | 491.6 | 2.02 | 21.38 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.5σ; odd/even depths differ by 9.8σ (684 and 219 ppm): an eclipsing binary at 67.3994 d?) |
| 24.76429 d | 408.4 | 2.34 | 21.26 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 1, 8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.1σ; odd/even depths differ by 11.4σ (643 and 202 ppm): an eclipsing binary at 49.5286 d?) |

![Periodogram, K2](figures/residual_k2.svg)

