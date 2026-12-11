# HR 858

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 178155732 | 9 | 30 min, 2 min | 131,781 | 2458386 to 2461318 |

## HR 858 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | 46 | 5.31 | 0.01449 +0.00017 −0.00017 | 86.10 +0.29 −0.30 | 0.568 +0.030 −0.033 | 8.34 +0.18 −0.19 | 2.772 +0.035 −0.032 | 210 +5 −5 | ok, 46 windows |

**All missions on one line:** 46 times over 8.0 yr; T0 2460126.402571 ± 0.004490, P 3.58492170 ± 1.4e-5 d; χ²ᵣ 73.17, scatter 45.27 min (median error 5.31 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 2050.5 d, half-amplitude 161.5 ± 24.7 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 3.56e-30.

![O − C of HR 858 b](figures/HR_858_b_oc.svg)

![HR 858 b folded, TESS](figures/HR_858_b_tess_fold.svg)

## HR 858 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | part by part | — | 0.01407 +0.00023 −0.00021 | 86.48 +0.13 −0.15 | 0.720 +0.017 −0.016 | 11.72 +0.22 −0.24 | 2.786 +0.034 −0.031 | 198 +6 −6 | ok, 36 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2458421.58115 ± null, P 5.9748505 ± 1.44e-11 d, 135 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HR 858 c folded, TESS](figures/HR_858_c_tess_fold.svg)

## HR 858 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 18 | 5.83 | 0.01472 +0.00020 −0.00021 | 87.75 +0.10 −0.10 | 0.700 +0.017 −0.018 | 17.84 +0.38 −0.36 | 3.534 +0.037 −0.035 | 217 +6 −6 | ok, 18 windows |

**All missions on one line:** 18 times over 8.0 yr; T0 2460273.994393 ± 0.001210, P 11.23048620 ± 1.2e-5 d; χ²ᵣ 2.863, scatter 9.12 min (median error 5.83 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -701.5 ± 1470 ms/yr (ΔBIC 2.242).

![O − C of HR 858 d](figures/HR_858_d_oc.svg)

![HR 858 d folded, TESS](figures/HR_858_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HR 858 b, HR 858 c, HR 858 d subtracted; 130,014 points over 2932.27 d, white noise 162.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.39485 d | 147.1 | 10.2 | 13.43 | 3 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 29, -4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ) |
| 79.06465 d | 168.3 | 10.2 | 13.21 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 56.959 d | 138.7 | 10.1 | 12.68 | 3 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 49, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ) |
| 83.54341 d | 104.9 | 11 | 11.87 | 3 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 34, -5.9σ; another planet's transit or a gap's edge?)) |
| 92.82467 d | 118.3 | 10.1 | 11.82 | 3 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 30, -6.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

