# GJ 357

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 413248763 | 5 | 2 min | 77,114 | 2458518 to 2461074 |

## GJ 357 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | 28 | 1.96 | 0.03139 +0.00045 −0.00047 | 89.05 +0.43 −0.33 | 0.367 +0.105 −0.157 | 22.18 +1.10 −1.09 | 1.305 +0.010 −0.010 | 985 +28 −29 | ok, 28 windows |

**All missions on one line:** 28 times over 7.0 yr; T0 2459807.237997 ± 0.000213, P 3.93060485 ± 9.2e-7 d; χ²ᵣ 1.041, scatter 2.065 min (median error 1.96 min). No flag.

No period stands out in the O − C.

Period change (not significant): 60.71 ± 83.6 ms/yr (ΔBIC 2.783).

![O − C of GJ 357 b](figures/GJ_357_b_oc.svg)

![GJ 357 b folded, TESS](figures/GJ_357_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 357 b subtracted; 76,756 points over 2555.91 d, white noise 579.4 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 7.47. Listed: 65.08255 d (1115 ppm, SNR 14.86, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.08255 d | 1115 | 2.64 | 14.86 | 2 | threshold (single event: one transit carries 95% of the SNR²) |
| 39.65968 d | 1114 | 2.64 | 14.84 | 2 | alias (single event: one transit carries 95% of the SNR²) |
| 55.65265 d | 746.4 | 2.62 | 12.75 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 13, -5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 8.1σ (264 and 1210 ppm): an eclipsing binary at 111.3053 d?) |
| 60.29038 d | 746.2 | 2.62 | 12.74 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 12, -5.8σ; another planet's transit or a gap's edge?)) |
| 45.21778 d | 746.2 | 2.62 | 12.74 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 16, -5.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

