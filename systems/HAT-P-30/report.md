# HAT-P-30

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 455135327 | 4 | 2 min | 66,084 | 2458492 to 2460717 |

## HAT-P-30 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | 33 | 0.618 | 0.10970 +0.00077 −0.00069 | 83.10 +0.06 −0.11 | 0.867 +0.005 −0.004 | 6.95 +0.05 −0.06 | 2.239 +0.016 −0.009 | 12035 +170 −152 | ok, not converged, 33 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 33 times over 6.1 yr; T0 2459633.019390 ± 0.000080, P 2.81060073 ± 2.7e-7 d; χ²ᵣ 1.103, scatter 0.6575 min (median error 0.618 min). No flag.

No period stands out in the O − C.

Period change (not significant): -4.153 ± 26.4 ms/yr (ΔBIC 3.469).

![O − C of HAT-P-30 b](figures/HAT-P-30_b_oc.svg)

![HAT-P-30 b folded, TESS](figures/HAT-P-30_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-30 b subtracted; 65,834 points over 2225.34 d, white noise 977.5 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 5.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.09119 d | 645.9 | 1.5 | 7.62 | 4 | alias |
| 56.77693 d | 889 | 0.834 | 6.719 | 3 | alias (single event: one transit carries 54% of the SNR²; odd/even depths differ by 3.2σ) |
| 49.20667 d | 888.9 | 0.834 | 6.719 | 3 | alias (single event: one transit carries 54% of the SNR²; odd/even depths differ by 3.2σ) |
| 43.41765 d | 888.9 | 0.834 | 6.719 | 3 | alias (single event: one transit carries 54% of the SNR²; odd/even depths differ by 3.2σ) |
| 52.72144 d | 888.2 | 0.834 | 6.716 | 3 | alias (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

