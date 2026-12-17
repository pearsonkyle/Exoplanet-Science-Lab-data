# Kepler-705

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122066949 | 8 | 10 min, 3 min, 2 min | 71,907 | 2459391 to 2460559 |
| Kepler | kplr006435936 | 26 | 29 min, 59 s | 686,856 | 2454965 to 2456424 |

## Kepler-705 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | 20 | 14.2 | 0.03893 +0.00114 −0.00105 | 89.73 +0.09 −0.07 | 0.425 +0.093 −0.125 | 90.37 +4.06 −3.65 | 4.496 +0.094 −0.124 | 1516 +90 −80 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 20 times over 3.7 yr; T0 2455762.893982 ± 0.003720, P 56.05573554 ± 4.4e-4 d; χ²ᵣ 2.909, scatter 23.8 min (median error 14.2 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -134000 ± 84500 ms/yr (ΔBIC -4.311).

![O − C of Kepler-705 b](figures/Kepler-705_b_oc.svg)

**Velocities:** no velocities.

![Kepler-705 b folded, Kepler](figures/Kepler-705_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-705 b subtracted; 71,546 points over 1168.56 d, white noise 21620 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.54735 d | 74800 | 2.26 | 12.73 | 2 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 13, -5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ (74908 and -96 ppm): an eclipsing binary at 165.0947 d?) |
| 73.16261 d | 68910 | 2.45 | 12.37 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 14, -5.5σ; another planet's transit or a gap's edge?)) |
| 98.39675 d | 65890 | 2.26 | 12.3 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 9, 5.8σ; another planet's transit or a gap's edge?)) |
| 85.44338 d | 48520 | 3.17 | 11.69 | 2 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 11, 7.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.1σ; odd/even depths differ by 9.1σ (96218 and 19001 ppm): an eclipsing binary at 170.8868 d?) |
| 83.648 d | 51630 | 2.47 | 11.22 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 11, 7.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 9.2σ (106960 and 18992 ppm): an eclipsing binary at 167.2960 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-705 b subtracted; 685,068 points over 1459.46 d, white noise 775.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7048707 d | 81.67 | 1.45 | 7.843 | 1556 | threshold (inconsistent depths: χ²/dof 1.2) |
| 2.114656 d | 81.68 | 2.89 | 6.476 | 550 | alias |
| 5.708369 d | 266.8 | 0.74 | 6.459 | 80 | candidate (one transit deviates (epoch 255, 4.7σ; another planet's transit or a gap's edge?)) |
| 1.409777 d | 59.48 | 3.55 | 6.433 | 828 | alias |
| 15.00888 d | 284.9 | 1.41 | 5.745 | 72 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

