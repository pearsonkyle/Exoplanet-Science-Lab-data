# HAT-P-59

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 229400092 | 39 | 30 min, 2 min, 10 min | 482,557 | 2458683 to 2460663 |

## HAT-P-59 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 208 | 205 | 1.26 | 0.10369 +0.00048 −0.00048 | 85.30 +0.07 −0.06 | 0.815 +0.005 −0.006 | 9.95 +0.08 −0.07 | 2.379 +0.010 −0.011 | 10751 +99 −99 | ok, 103 windows |

TESS fit: 103 of 205 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 205 times over 5.4 yr; T0 2459836.282584 ± 0.000064, P 4.14197939 ± 4.4e-7 d; χ²ᵣ 0.8262, scatter 2.718 min (median error 1.26 min). No flag.

No period stands out in the O − C.

Period change (not significant): 77.27 ± 50.2 ms/yr (ΔBIC 2.951).

![O − C of HAT-P-59 b](figures/HAT-P-59_b_oc.svg)

![HAT-P-59 b folded, TESS](figures/HAT-P-59_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-59 b subtracted; 480,218 points over 1979.4 d, white noise 1867 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.22154 d | 1037 | 4.11 | 13.61 | 8 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 55.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.1σ (283 and 1431 ppm): an eclipsing binary at 170.4431 d?) |
| 82.50719 d | 828.5 | 4.3 | 12.61 | 10 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 8, 54.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.3σ; odd/even depths differ by 9.2σ (193 and 1407 ppm): an eclipsing binary at 165.0144 d?) |
| 60.79815 d | 570.4 | 4.64 | 10.37 | 13 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 57.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.5σ; odd/even depths differ by 13.6σ (1755 and 103 ppm): an eclipsing binary at 121.5963 d?) |
| 36.47981 d | 390.1 | 4.8 | 10.25 | 24 | alias (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 152.1; odd/even depths differ by 9.3σ; odd/even depths differ by 9.2σ (811 and 99 ppm): an eclipsing binary at 72.9596 d?) |
| 66.04095 d | 495.3 | 4.77 | 9.548 | 13 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 57.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.1σ (876 and 123 ppm): an eclipsing binary at 132.0819 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

