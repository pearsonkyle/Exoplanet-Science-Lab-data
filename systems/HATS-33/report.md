# HATS-33

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 360742636 | 5 | 2 min | 80,235 | 2458654 to 2461205 |

## HATS-33 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | 48 | 0.746 | 0.11367 +0.00078 −0.00070 | 87.95 +0.57 −0.42 | 0.287 +0.053 −0.076 | 8.05 +0.15 −0.13 | 2.614 +0.010 −0.011 | 12921 +177 −160 | ok, 48 windows |

**All missions on one line:** 48 times over 7.0 yr; T0 2459888.151271 ± 0.000097, P 2.54956181 ± 2.5e-7 d; χ²ᵣ 1.6, scatter 1.274 min (median error 0.746 min). No flag.

No period stands out in the O − C.

Period change (not significant): 36.82 ± 27.4 ms/yr (ΔBIC 0.987).

![O − C of HATS-33 b](figures/HATS-33_b_oc.svg)

![HATS-33 b folded, TESS](figures/HATS-33_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-33 b subtracted; 79,874 points over 2550.55 d, white noise 2014 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 7.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.94069 d | 2121 | 5.92 | 12.82 | 3 | alias (single event: one transit carries 69% of the SNR²) |
| 44.12204 d | 2166 | 7.01 | 12.49 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 65.56445 d | 1938 | 3.91 | 12.06 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 35.76161 d | 1428 | 3.9 | 11.23 | 3 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 11, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (2447 and 981 ppm): an eclipsing binary at 71.5232 d?) |
| 59.13679 d | 1700 | 4.21 | 11.14 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 6, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (1054 and 2433 ppm): an eclipsing binary at 118.2736 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

