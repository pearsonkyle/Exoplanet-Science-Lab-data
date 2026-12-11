# HD 148797

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 221567884 | 6 | 30 min, 10 min, 3 min, 2 min | 58,109 | 2458628 to 2461177 |

## HD 148797 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 5 | 3.38 | 0.04979 +0.00087 −0.00075 | 88.66 +0.06 −0.07 | 0.868 +0.011 −0.012 | 35.24 +1.24 −1.26 | 5.730 +0.096 −0.083 | 2479 +88 −74 | ok, 5 windows |

**All missions on one line:** 5 times over 6.9 yr; T0 2460122.195486 ± 0.004100, P 42.09863939 ± 1.7e-4 d; χ²ᵣ 15.11, scatter 10.58 min (median error 3.38 min). Flags: excess scatter.

![O − C of HD 148797 b](figures/HD_148797_b_oc.svg)

![HD 148797 b folded, TESS](figures/HD_148797_b_tess_fold.svg)

## HD 148797 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 2.7 | 0.05004 +0.00055 −0.00051 | 89.10 +0.07 −0.06 | 0.762 +0.020 −0.027 | 48.28 +2.06 −1.88 | 7.891 +0.097 −0.098 | 2504 +55 −51 | ok, 3 windows |

**All missions on one line:** 3 times over 4.9 yr; T0 2460258.766255 ± 0.005770, P 68.15133281 ± 5.1e-4 d; χ²ᵣ 27.19, scatter 9.119 min (median error 2.7 min). No flag.

![O − C of HD 148797 c](figures/HD_148797_c_oc.svg)

![HD 148797 c folded, TESS](figures/HD_148797_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 148797 b, HD 148797 c subtracted; 57,796 points over 2549.91 d, white noise 606.5 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5700. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.87924 d | 942300 | 6.48 | 5771 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, -1809.2σ; another planet's transit or a gap's edge?)) |
| 81.35841 d | 1023000 | 4.3 | 5162 | 2 | untested (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, -556.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 560.0σ; odd/even depths differ by 3833.3σ (1056945 and 863 ppm): an eclipsing binary at 162.7168 d?) |
| 88.503 d | 440200 | 7.94 | 4266 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 25, 3814.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5009.2σ; odd/even depths differ by 5009.3σ (1047624 and 481 ppm): an eclipsing binary at 177.0060 d?) |
| 69.14297 d | 440200 | 7.94 | 4266 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 32, 3814.3σ; another planet's transit or a gap's edge?)) |
| 85.09904 d | 439600 | 7.94 | 4260 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 26, 3812.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

