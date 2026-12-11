# Kepler-1024

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137349536 | 1 | 2 min | 17,074 | 2460313 to 2460340 |
| Kepler | kplr003118797 | 14 | 29 min | 54,967 | 2455185 to 2456424 |

## Kepler-1024 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 0.65) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | 16 | 12.3 | 0.04113 +0.00084 −0.00081 | 89.90 +0.07 −0.09 | 0.128 +0.113 −0.088 | 74.96 +1.61 −1.75 | 6.967 +0.115 −0.122 | 1692 +70 −66 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 0.65; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 16 times over 3.1 yr; T0 2455751.714808 ± 0.002210, P 66.41609932 ± 3.9e-4 d; χ²ᵣ 0.9604, scatter 13.25 min (median error 12.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): 9508 ± 84900 ms/yr (ΔBIC 2.76).

![O − C of Kepler-1024 b](figures/Kepler-1024_b_oc.svg)

![Kepler-1024 b folded, Kepler](figures/Kepler-1024_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1024 b subtracted; 16,961 points over 26.6623 d, white noise 66210 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.903488 d | 34190 | 5.69 | 10.27 | 4 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 1, -6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 8.1σ (-1382 and 55916 ppm): an eclipsing binary at 13.8070 d?) |
| 7.209995 d | 46910 | 2.61 | 8.764 | 4 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 1, -4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.9σ (15499 and 65947 ppm): an eclipsing binary at 14.4200 d?) |
| 4.572326 d | 23740 | 3.66 | 8.053 | 6 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 16.1) |
| 9.727576 d | 36880 | 3.99 | 7.947 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.9σ; odd/even depths differ by 6.7σ (4612 and 66969 ppm): an eclipsing binary at 19.4552 d?) |
| 3.459844 d | 16830 | 5.36 | 7.639 | 8 | alias (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 17.1; odd/even depths differ by 6.6σ; odd/even depths differ by 6.7σ (4401 and 34312 ppm): an eclipsing binary at 6.9197 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1024 b subtracted; 54,810 points over 1238.54 d, white noise 795.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.891428 d | 422.3 | 0.669 | 6.527 | 0 |  (0 transits with data) |
| 13.4084 d | 459.6 | 0.755 | 6.199 | 0 |  (0 transits with data) |
| 4.428197 d | 401.7 | 0.332 | 6.023 | 0 |  (0 transits with data) |
| 5.627319 d | 280.6 | 0.676 | 5.459 | 0 |  (0 transits with data) |
| 14.8751 d | 290 | 1.6 | 5.272 | 72 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

