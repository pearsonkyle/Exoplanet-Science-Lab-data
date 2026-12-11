# HAT-P-4

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138294130 | 5 | 2 min | 44,779 | 2458956 to 2460452 |

## HAT-P-4 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | 23 | 1.07 | 0.08444 +0.00034 −0.00035 | 89.13 +0.62 −0.84 | 0.092 +0.086 −0.065 | 6.00 +0.03 −0.06 | 4.230 +0.015 −0.014 | 7130 +58 −58 | ok, 23 windows |

**All missions on one line:** 23 times over 4.1 yr; T0 2459707.822352 ± 0.000213, P 3.05652394 ± 1.2e-6 d; χ²ᵣ 1.692, scatter 2.279 min (median error 1.07 min). No flag.

No period stands out in the O − C.

Period change (not significant): -173.9 ± 157 ms/yr (ΔBIC 1.051).

![O − C of HAT-P-4 b](figures/HAT-P-4_b_oc.svg)

![HAT-P-4 b folded, TESS](figures/HAT-P-4_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-4 b subtracted; 44,459 points over 1496.48 d, white noise 1460 ppm; periods 0.5 to 42.047 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.73586 d | 601.1 | 5.07 | 6.37 | 4 | alias (single event: one transit carries 67% of the SNR²) |
| 11.05514 d | 371.2 | 6.51 | 6.316 | 8 | alias (one transit deviates (epoch 130, 3.2σ; another planet's transit or a gap's edge?)) |
| 11.4846 d | 720.1 | 3.58 | 6.096 | 4 | candidate (single event: one transit carries 56% of the SNR²) |
| 14.7158 d | 351.2 | 7.8 | 5.794 | 5 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 97, 3.0σ; another planet's transit or a gap's edge?)) |
| 5.528041 d | 277.3 | 5.62 | 5.628 | 14 | alias (one transit deviates (epoch 260, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

