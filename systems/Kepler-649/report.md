# Kepler-649

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 352012975 | 11 | 30 min, 10 min, 2 min | 98,384 | 2458683 to 2460559 |
| Kepler | kplr008805348 | 17 | 29 min, 59 s | 99,681 | 2454954 to 2456424 |

## Kepler-649 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.95) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | 40 | 6.73 | 0.02298 +0.00029 −0.00033 | 89.44 +0.14 −0.12 | 0.433 +0.068 −0.095 | 43.94 +1.90 −1.68 | 4.819 +0.049 −0.046 | 528 +13 −15 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.95; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 40 times over 3.9 yr; T0 2455696.159432 ± 0.001150, P 29.90718855 ± 7.7e-5 d; χ²ᵣ 2.686, scatter 11.01 min (median error 6.73 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -26290 ± 12400 ms/yr (ΔBIC -8.345).

![O − C of Kepler-649 b](figures/Kepler-649_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-649 b folded, Kepler](figures/Kepler-649_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-649 b subtracted; 97,852 points over 1875.84 d, white noise 4654 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.21453 d | 10080 | 3.73 | 16.89 | 4 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 12, 25.2σ; another planet's transit or a gap's edge?)) |
| 91.70028 d | 8531 | 4.41 | 16.11 | 4 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 11, 23.9σ; another planet's transit or a gap's edge?)) |
| 90.68096 d | 12370 | 4.05 | 15.18 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 11, 13.4σ; another planet's transit or a gap's edge?)) |
| 70.32941 d | 6022 | 4.41 | 14.74 | 4 | threshold (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 293.7; odd/even depths differ by 5.8σ; odd/even depths differ by 5.9σ (8261 and 3452 ppm): an eclipsing binary at 140.6588 d?) |
| 73.36217 d | 4926 | 4.41 | 12.56 | 5 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 14, 28.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-649 b subtracted; 99,368 points over 1470.36 d, white noise 127.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.24401 d | 128.1 | 0.586 | 6.694 | 1 |  (1 transit with data) |
| 22.96634 d | 111.4 | 0.653 | 6.265 | 1 |  (1 transit with data) |
| 36.14063 d | 75.76 | 2.07 | 6.108 | 32 | alias |
| 1.533382 d | 23.79 | 0.668 | 5.492 | 18 | alias (odd/even depths differ by 3.0σ (11 and 37 ppm): an eclipsing binary at 3.0668 d?) |
| 3.221172 d | 40.79 | 0.449 | 5.317 | 8 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

