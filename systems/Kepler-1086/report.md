# Kepler-1086

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009351316 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1086 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 73 | folded (SNR 28.5) | — | 0.02893 +0.00059 −0.00063 | 89.12 +0.07 −0.07 | 0.613 +0.034 −0.038 | 39.99 +1.06 −1.05 | 2.968 +0.059 −0.066 | 837 +35 −36 | ok, 72 windows |

Kepler: too shallow to time transit by transit; all 78 transits folded at one period: T0 2455703.46790 ± 0.00248, P 18.7842617 ± 0.000111 d, 768 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1086 b folded, Kepler](figures/Kepler-1086_b_kepler_fold.svg)

## Kepler-1086 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | 7 | 13.2 | 0.03939 +0.00114 −0.00113 | 89.84 +0.03 −0.02 | 0.479 +0.062 −0.074 | 168.60 +4.25 −4.72 | 6.749 +0.175 −0.166 | 1551 +91 −88 | ok, 7 windows |

**All missions on one line:** 7 times over 3.5 yr; T0 2455817.077645 ± 0.007100, P 161.51455122 ± 2.6e-3 d; χ²ᵣ 4.871, scatter 47.39 min (median error 13.2 min). Flags: excess scatter.

![O − C of Kepler-1086 c](figures/Kepler-1086_c_oc.svg)

![Kepler-1086 c folded, Kepler](figures/Kepler-1086_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1086 b, Kepler-1086 c subtracted; 64,585 points over 1459.45 d, white noise 507.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.22141 d | 629.5 | 1.84 | 8.094 | 13 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 5, 11.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.4σ (1011 and 171 ppm): an eclipsing binary at 198.4428 d?) |
| 83.48106 d | 540.8 | 1.93 | 8.08 | 17 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 5, 11.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.2σ (795 and 358 ppm): an eclipsing binary at 166.9621 d?) |
| 73.98921 d | 507.3 | 1.89 | 7.854 | 18 | threshold (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 12.9) |
| 89.49671 d | 636.4 | 1.95 | 7.77 | 12 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 5, 11.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.9σ (914 and 271 ppm): an eclipsing binary at 178.9934 d?) |
| 52.96048 d | 486.2 | 1.69 | 7.767 | 23 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 9, 11.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

