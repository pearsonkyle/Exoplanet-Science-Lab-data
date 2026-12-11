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

**TESS:** KELT-24 b subtracted; 161,764 points over 1684.1 d, white noise 366.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.8. Listed: 85.5378 d (1872 ppm, SNR 26.07, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.5378 d | 1872 | 7.11 | 26.07 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 8, 13.7σ; another planet's transit or a gap's edge?)) |
| 99.82973 d | 1771 | 7.72 | 24.28 | 3 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 196.2; odd/even depths differ by 5.7σ (1794 and 609 ppm): an eclipsing binary at 199.6595 d?) |
| 59.84065 d | 1660 | 7.74 | 23.31 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, 14.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.7σ; odd/even depths differ by 20.7σ (229 and 3167 ppm): an eclipsing binary at 119.6813 d?) |
| 82.15516 d | 1591 | 7.72 | 23.31 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 8, 15.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.9σ; odd/even depths differ by 20.9σ (303 and 3172 ppm): an eclipsing binary at 164.3103 d?) |
| 64.17932 d | 1736 | 7.72 | 23.3 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.7σ; odd/even depths differ by 20.7σ (3172 and 78 ppm): an eclipsing binary at 128.3586 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

