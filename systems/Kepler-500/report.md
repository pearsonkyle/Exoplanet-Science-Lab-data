# Kepler-500

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271968263 | 4 | 2 min | 74,624 | 2460313 to 2460559 |
| Kepler | kplr008041216 | 18 | 29 min, 59 s | 227,617 | 2454965 to 2456424 |

## Kepler-500 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.19) | — | — | — | — | — | — | — | not run |
| Kepler | 142 | 136 | 8.57 | 0.02419 +0.00033 −0.00032 | 87.92 +0.31 −0.27 | 0.572 +0.050 −0.063 | 15.75 +0.72 −0.64 | 3.510 +0.043 −0.042 | 585 +16 −16 | ok, 136 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.19; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 136 times over 4.0 yr; T0 2455690.993661 ± 0.000552, P 8.50833551 ± 1.1e-5 d; χ²ᵣ 1.286, scatter 10.39 min (median error 8.57 min). No flag.

No period stands out in the O − C.

Period change (not significant): 555.3 ± 1780 ms/yr (ΔBIC 4.788).

![O − C of Kepler-500 b](figures/Kepler-500_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-500 b folded, Kepler](figures/Kepler-500_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-500 b subtracted; 74,314 points over 246.344 d, white noise 13680 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.29493 d | 7351 | 6.34 | 9.246 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 3, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.2σ (10928 and 4173 ppm): an eclipsing binary at 130.5899 d?) |
| 64.08162 d | 7856 | 5.37 | 9.096 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 3, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (11427 and 4442 ppm): an eclipsing binary at 128.1632 d?) |
| 63.04394 d | 8204 | 4.54 | 8.733 | 2 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 3, 2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (11814 and 4708 ppm): an eclipsing binary at 126.0879 d?) |
| 88.67999 d | 6658 | 6.34 | 8.375 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 2, 3.7σ; another planet's transit or a gap's edge?)) |
| 59.11832 d | 6656 | 6.34 | 8.372 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 3, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.2σ (10927 and 2700 ppm): an eclipsing binary at 118.2366 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-500 b subtracted; 227,058 points over 1459.45 d, white noise 187.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6652762 d | 38.99 | 0.287 | 6.128 | 175 | alias |
| 11.89062 d | 51.87 | 2.83 | 6.095 | 105 | alias |
| 3.366125 d | 46.07 | 1.01 | 6.03 | 60 | alias |
| 5.950208 d | 49.61 | 1.33 | 5.652 | 153 | alias |
| 3.631729 d | 55.13 | 0.659 | 5.617 | 32 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

