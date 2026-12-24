# HD 63935

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 453211454 | 7 | 2 min, 10 min, 3 min | 84,385 | 2458492 to 2461063 |

## HD 63935 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 14 | 1.73 | 0.02799 +0.00029 −0.00029 | 89.29 +0.35 −0.26 | 0.231 +0.078 −0.112 | 18.79 +0.34 −0.42 | 3.693 +0.022 −0.022 | 783 +16 −16 | ok, 14 windows |

**All missions on one line:** 14 times over 6.1 yr; T0 2459780.798203 ± 0.000497, P 9.05881770 ± 6.2e-6 d; χ²ᵣ 2.217, scatter 2.407 min (median error 1.73 min). No flag.

No period stands out in the O − C.

Period change (not significant): 547.2 ± 602 ms/yr (ΔBIC 0.8081).

![O − C of HD 63935 b](figures/HD_63935_b_oc.svg)

![HD 63935 b folded, TESS](figures/HD_63935_b_tess_fold.svg)

## HD 63935 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 1.92 | 0.02865 +0.00030 −0.00030 | 89.87 +0.09 −0.13 | 0.073 +0.071 −0.051 | 31.90 +0.22 −0.25 | 5.251 +0.028 −0.033 | 821 +17 −17 | ok, 7 windows |

**All missions on one line:** 7 times over 4.0 yr; T0 2459959.444320 ± 0.000585, P 21.40049381 ± 2.2e-5 d; χ²ᵣ 1.197, scatter 4.177 min (median error 1.92 min). No flag.

![O − C of HD 63935 c](figures/HD_63935_c_oc.svg)

![HD 63935 c folded, TESS](figures/HD_63935_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 63935 b, HD 63935 c subtracted; 84,009 points over 2571.31 d, white noise 370.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.4. Listed: 50.85017 d (3165 ppm, SNR 34.83, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.85017 d | 3165 | 1.68 | 34.83 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 43, -9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.2σ; odd/even depths differ by 21.1σ (411 and 3103 ppm): an eclipsing binary at 101.7003 d?) |
| 83.5217 d | 1490 | 1.53 | 29.36 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 21, 17.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.3σ; odd/even depths differ by 24.4σ (3125 and 505 ppm): an eclipsing binary at 167.0434 d?) |
| 41.76085 d | 1490 | 1.53 | 29.36 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 42, 17.8σ; another planet's transit or a gap's edge?)) |
| 79.72526 d | 1490 | 1.53 | 29.35 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 22, 17.9σ; another planet's transit or a gap's edge?)) |
| 47.40421 d | 1490 | 1.53 | 29.35 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 37, 17.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.3σ; odd/even depths differ by 24.4σ (3125 and 505 ppm): an eclipsing binary at 94.8084 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
