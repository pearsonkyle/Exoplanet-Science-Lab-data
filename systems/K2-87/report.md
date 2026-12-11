# K2-87

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 17409453 | 4 | 2 min | 62,166 | 2459474 to 2460259 |
| K2 | ktwo210731500 | 2 | 29 min | 6,223 | 2457062 to 2457901 |

## K2-87 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | folded (SNR 10.8) | — | 0.04772 +0.00274 −0.00259 | 87.75 +0.66 −0.50 | 0.569 +0.106 −0.147 | 14.53 +0.84 −0.81 | 4.506 +0.281 −0.303 | 2278 +269 −241 | ok, 10 windows |
| K2 | 14 | 7 | 5.57 | 0.05059 +0.00112 −0.00135 | 87.72 +0.44 −0.37 | 0.576 +0.061 −0.088 | 14.47 +0.82 −0.74 | 4.525 +0.105 −0.095 | 2560 +115 −135 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 12 transits folded at one period: T0 2459863.85115 ± 0.00417, P 9.7264294 ± 0.000179 d, 2060 ppm in the fold.

**All missions on one line:** 7 times over 2.2 yr; T0 2457111.210582 ± 0.001590, P 9.72667370 ± 1.5e-4 d; χ²ᵣ 0.9248, scatter 6.384 min (median error 5.57 min). No flag.

![O − C of K2-87 b](figures/K2-87_b_oc.svg)

![K2-87 b folded, TESS](figures/K2-87_b_tess_fold.svg)

![K2-87 b folded, K2](figures/K2-87_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-87 b subtracted; 61,929 points over 785.217 d, white noise 6266 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.79797 d | 4686 | 3.78 | 8.307 | 2 | untested (single event: one transit carries 83% of the SNR²) |
| 18.32691 d | 2839 | 1.74 | 6.077 | 4 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 1, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (4800 and 1588 ppm): an eclipsing binary at 36.6538 d?) |
| 63.59376 d | 3897 | 2.7 | 6.026 | 2 | untested (single event: one transit carries 72% of the SNR²) |
| 4.835289 d | 705.8 | 5.93 | 6 | 18 | alias (one transit deviates (epoch 7, 4.7σ; another planet's transit or a gap's edge?)) |
| 10.51285 d | 1797 | 2.09 | 5.917 | 8 | unstable (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 3, 5.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-87 b subtracted; 5,935 points over 839.016 d, white noise 881.4 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 14.4. Listed: 46.82421 d (23170 ppm, SNR 30.18, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.56559 d | 41820 | 0.559 | 38.19 | 0 |  (0 transits with data) |
| 39.99854 d | 39860 | 1.34 | 30.84 | 0 |  (0 transits with data) |
| 46.82421 d | 23170 | 2.83 | 30.18 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 16, 11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.9σ; odd/even depths differ by 14.5σ (13887 and 36508 ppm): an eclipsing binary at 93.6484 d?; odd/even transits offset by 16.0 min (3.2σ): an eccentric eclipsing binary at 93.6484 d?) |
| 22.15345 d | 4020 | 1.42 | 16.39 | 2 | candidate (one transit deviates (epoch 35, 21.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ (2561 and 5588 ppm): an eclipsing binary at 44.3069 d?) |
| 15.23926 d | 2877 | 1.27 | 15.56 | 4 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 51, 30.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 5.0σ (4019 and 2105 ppm): an eclipsing binary at 30.4785 d?) |

![Periodogram, K2](figures/residual_k2.svg)

