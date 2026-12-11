# HATS-14

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 29344935 | 5 | 2 min | 77,526 | 2458325 to 2460907 |

## HATS-14 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | 39 | 3.16 | 0.11410 +0.00151 −0.00154 | 88.39 +0.87 −0.59 | 0.248 +0.083 −0.133 | 8.78 +0.18 −0.18 | 2.620 +0.025 −0.023 | 13018 +346 −349 | ok, 39 windows |

**All missions on one line:** 39 times over 7.1 yr; T0 2459731.641183 ± 0.000350, P 2.76675911 ± 9.2e-7 d; χ²ᵣ 0.8025, scatter 2.805 min (median error 3.16 min). No flag.

No period stands out in the O − C.

Period change (not significant): -196.4 ± 101 ms/yr (ΔBIC -0.1329).

![O − C of HATS-14 b](figures/HATS-14_b_oc.svg)

![HATS-14 b folded, TESS](figures/HATS-14_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-14 b subtracted; 77,114 points over 2581.79 d, white noise 7921 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 6.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.78512 d | 10910 | 4.75 | 12.82 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 60.65426 d | 11510 | 6.12 | 12.82 | 2 | untested (single event: one transit carries 65% of the SNR²) |
| 51.98937 d | 11010 | 5.62 | 12.81 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 81.09591 d | 7144 | 3.7 | 11.31 | 2 | untested (single event: one transit carries 76% of the SNR²) |
| 64.99126 d | 6446 | 4.38 | 10.8 | 2 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 28, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.7σ (4211 and 10192 ppm): an eclipsing binary at 129.9825 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

