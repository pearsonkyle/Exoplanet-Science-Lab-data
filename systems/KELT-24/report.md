# KELT-24

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 349827430 | 10 | 2 min | 162,448 | 2458683 to 2460367 |

## KELT-24 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | 43 | 0.284 | 0.08697 +0.00010 −0.00010 | 89.51 +0.31 −0.24 | 0.092 +0.043 −0.058 | 10.67 +0.04 −0.05 | 4.305 +0.003 −0.004 | 7564 +17 −17 | ok, not converged, 43 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 43 times over 4.6 yr; T0 2459484.231384 ± 0.000036, P 5.55149247 ± 3.8e-7 d; χ²ᵣ 1.456, scatter 0.4302 min (median error 0.284 min). No flag.

No period stands out in the O − C.

Period change (not significant): -101.5 ± 46.5 ms/yr (ΔBIC -3.194).

![O − C of KELT-24 b](figures/KELT-24_b_oc.svg)

![KELT-24 b folded, TESS](figures/KELT-24_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-24 b subtracted; 161,778 points over 1684.1 d, white noise 366.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.77. Listed: 85.54154 d (1953 ppm, SNR 26.14, 2 transits); 99.82973 d (1774 ppm, SNR 24.07, 3 transits); 81.04736 d (856.6 ppm, SNR 12.3, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.54154 d | 1953 | 6.54 | 26.14 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 8, 13.7σ; another planet's transit or a gap's edge?)) |
| 99.82973 d | 1774 | 7.72 | 24.07 | 3 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 192.5; odd/even depths differ by 5.7σ (1797 and 609 ppm): an eclipsing binary at 199.6595 d?) |
| 59.83977 d | 1742 | 7.11 | 23.49 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, 14.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.9σ; odd/even depths differ by 20.9σ (235 and 3312 ppm): an eclipsing binary at 119.6795 d?) |
| 89.76147 d | 1734 | 7.11 | 23.49 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 15.0σ; another planet's transit or a gap's edge?)) |
| 44.88073 d | 1734 | 7.11 | 23.49 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, 15.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)
