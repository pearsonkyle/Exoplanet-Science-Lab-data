# HATS-57

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 178289267 | 6 | 30 min, 2 min | 58,859 | 2458411 to 2461345 |

## HATS-57 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | 52 | 0.999 | 0.12045 +0.00060 −0.00068 | 87.76 +0.32 −0.31 | 0.305 +0.038 −0.041 | 7.80 +0.09 −0.09 | 2.491 +0.010 −0.009 | 14509 +146 −163 | ok, 52 windows |

**All missions on one line:** 52 times over 8.0 yr; T0 2460201.983536 ± 0.000097, P 2.35061854 ± 1.8e-7 d; χ²ᵣ 0.8743, scatter 1.072 min (median error 0.999 min). No flag.

No period stands out in the O − C.

Period change (not significant): 9.771 ± 25.7 ms/yr (ΔBIC 3.807).

![O − C of HATS-57 b](figures/HATS-57_b_oc.svg)

![HATS-57 b folded, TESS](figures/HATS-57_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-57 b subtracted; 58,142 points over 2934.25 d, white noise 2550 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 5.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.92397 d | 2003 | 6.18 | 10.53 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 63.75597 d | 2003 | 6.18 | 10.53 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 51.31734 d | 1299 | 7.34 | 10.11 | 3 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, -3.7σ; another planet's transit or a gap's edge?)) |
| 42.08157 d | 1163 | 6.71 | 9.694 | 4 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 17, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (1646 and 534 ppm): an eclipsing binary at 84.1631 d?) |
| 58.44649 d | 1194 | 6.77 | 9.33 | 3 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 49, -3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 3.6σ (662 and 1642 ppm): an eclipsing binary at 116.8930 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

