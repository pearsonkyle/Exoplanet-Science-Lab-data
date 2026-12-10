# GJ 367

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 34068865 | 8 | 2 min, 3 min | 129,214 | 2458544 to 2461074 |

## GJ 367 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 588 | folded (SNR 32.5) | — | 0.01475 +0.00024 −0.00027 | 79.89 +1.36 −1.18 | 0.585 +0.046 −0.059 | 3.33 +0.13 −0.12 | 0.629 +0.011 −0.011 | 218 +7 −8 | ok, not converged, 586 windows |

TESS: too shallow to time transit by transit; all 658 transits folded at one period: T0 2459808.96988 ± 0.000559, P 0.3219226 ± 2.46e-7 d, 219 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

![GJ 367 b folded, TESS](figures/GJ_367_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 367 b subtracted; 128,689 points over 2529.85 d, white noise 449.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.12232 d | 1294 | 2.66 | 25.18 | 3 | threshold (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 83.3; odd/even depths differ by 10.6σ; odd/even depths differ by 10.9σ (2060 and 890 ppm): an eclipsing binary at 194.2446 d?) |
| 88.26625 d | 1660 | 3.14 | 24.82 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 8, -6.1σ; another planet's transit or a gap's edge?)) |
| 70.61325 d | 1661 | 3.14 | 24.8 | 2 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 10, -6.4σ; another planet's transit or a gap's edge?)) |
| 78.45804 d | 1674 | 2.89 | 24.41 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 9, -6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 12.2σ (711 and 2029 ppm): an eclipsing binary at 156.9161 d?; odd/even transits offset by 99.1 min (12.2σ): an eccentric eclipsing binary at 156.9161 d?) |
| 76.67553 d | 1007 | 2.67 | 22.5 | 3 | alias (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 148.6) |

![Periodogram, TESS](figures/residual_tess.svg)

