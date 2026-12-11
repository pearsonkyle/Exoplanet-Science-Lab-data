# HATS-27

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 248111245 | 5 | 2 min | 79,919 | 2458572 to 2461100 |

## HATS-27 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 22 | 3.73 | 0.08821 +0.00121 −0.00139 | 86.90 +1.61 −1.05 | 0.399 +0.105 −0.194 | 7.39 +0.45 −0.41 | 4.885 +0.062 −0.054 | 7781 +215 −243 | ok, 22 windows |

**All missions on one line:** 22 times over 6.9 yr; T0 2459593.625394 ± 0.000575, P 4.63704474 ± 3.0e-6 d; χ²ᵣ 1.149, scatter 3.68 min (median error 3.73 min). No flag.

No period stands out in the O − C.

Period change (not significant): -226.4 ± 243 ms/yr (ΔBIC 2.092).

![O − C of HATS-27 b](figures/HATS-27_b_oc.svg)

![HATS-27 b folded, TESS](figures/HATS-27_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-27 b subtracted; 79,639 points over 2527.99 d, white noise 4507 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 6.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.7512 d | 1135 | 10.5 | 8.809 | 5 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 13.6; odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (2183 and 886 ppm): an eclipsing binary at 49.5024 d?) |
| 76.06192 d | 3979 | 2.27 | 7.962 | 2 | alias (single event: one transit carries 84% of the SNR²; odd/even depths differ by 3.0σ (5734 and 2545 ppm): an eclipsing binary at 152.1238 d?) |
| 71.71553 d | 3979 | 2.27 | 7.962 | 2 | candidate (single event: one transit carries 84% of the SNR²; odd/even depths differ by 3.0σ (5734 and 2545 ppm): an eclipsing binary at 143.4311 d?) |
| 67.83901 d | 3979 | 2.27 | 7.962 | 2 | candidate (single event: one transit carries 84% of the SNR²; odd/even depths differ by 3.0σ (5734 and 2545 ppm): an eclipsing binary at 135.6780 d?) |
| 64.36009 d | 3979 | 2.27 | 7.962 | 2 | candidate (single event: one transit carries 84% of the SNR²; odd/even depths differ by 3.0σ (5734 and 2545 ppm): an eclipsing binary at 128.7202 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

