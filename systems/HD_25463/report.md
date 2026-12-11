# HD 25463

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 407966340 | 7 | 2 min, 3 min | 97,759 | 2458438 to 2461062 |

## HD 25463 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | 18 | 3.59 | 0.01716 +0.00020 −0.00019 | 86.55 +0.13 −0.12 | 0.708 +0.014 −0.015 | 11.77 +0.20 −0.22 | 3.355 +0.027 −0.027 | 295 +7 −7 | ok, 18 windows |

**All missions on one line:** 18 times over 5.0 yr; T0 2459408.349711 ± 0.001240, P 7.04912489 ± 1.5e-5 d; χ²ᵣ 4.744, scatter 11.71 min (median error 3.59 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -1903 ± 1450 ms/yr (ΔBIC -5.301).

![O − C of HD 25463 b](figures/HD_25463_b_oc.svg)

![HD 25463 b folded, TESS](figures/HD_25463_b_tess_fold.svg)

## HD 25463 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | folded (SNR 11.4) | — | 0.00990 +0.00061 −0.00060 | 82.16 +0.20 −0.17 | 0.917 +0.010 −0.014 | 6.72 +0.12 −0.11 | 1.484 +0.095 −0.074 | 98 +12 −12 | ok, 46 windows |

TESS: too shallow to time transit by transit; all 54 transits folded at one period: T0 2459750.46217 ± 0.00132, P 3.0440653 ± 0.00000532 d, 80 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 25463 c folded, TESS](figures/HD_25463_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 25463 b, HD 25463 c subtracted; 97,331 points over 2623.76 d, white noise 204.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.8. Listed: 87.6263 d (647.9 ppm, SNR 11.72, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.70891 d | 407.5 | 1.62 | 13.15 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 41, 4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.6σ (632 and 221 ppm): an eclipsing binary at 127.4178 d?) |
| 44.27229 d | 407.5 | 1.62 | 13.15 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 59, 4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.6σ (632 and 221 ppm): an eclipsing binary at 88.5446 d?) |
| 85.28079 d | 383.7 | 1.9 | 12.74 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 20, -4.4σ; another planet's transit or a gap's edge?)) |
| 77.52799 d | 383.4 | 1.9 | 12.73 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 22, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 6.9σ (630 and 195 ppm): an eclipsing binary at 155.0560 d?) |
| 94.75643 d | 383.4 | 1.9 | 12.73 | 2 | untested (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 18, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 6.9σ (630 and 195 ppm): an eclipsing binary at 189.5129 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

