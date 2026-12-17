# Kepler-518

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121112251 | 9 | 30 min, 2 min | 143,196 | 2458683 to 2460533 |
| Kepler | kplr006029239 | 37 | 29 min, 59 s | 1,283,079 | 2454954 to 2456424 |

## Kepler-518 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 5.47) | — | — | — | — | — | — | — | not run |
| Kepler | 138 | 136 | 2.98 | 0.02459 +0.00026 −0.00023 | 87.65 +0.12 −0.12 | 0.783 +0.016 −0.017 | 19.15 +0.60 −0.59 | 2.244 +0.016 −0.015 | 605 +13 −11 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.47; 7.1 and above the same search at other phases are needed).

Kepler fit: 68 of 136 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 136 times over 4.0 yr; T0 2455782.505230 ± 0.000160, P 8.51203490 ± 3.7e-6 d; χ²ᵣ 1.094, scatter 3.647 min (median error 2.98 min). No flag.

No period stands out in the O − C.

Period change (not significant): -757.7 ± 537 ms/yr (ΔBIC 2.737).

![O − C of Kepler-518 b](figures/Kepler-518_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-518 b folded, Kepler](figures/Kepler-518_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-518 b subtracted; 142,615 points over 1849.75 d, white noise 3554 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.54502 d | 2030 | 1.78 | 5.963 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 6.552328 d | 731 | 0.824 | 5.23 | 33 | candidate |
| 1.638584 d | 289 | 1.39 | 5.148 | 132 | candidate |
| 3.601883 d | 490.2 | 0.976 | 4.924 | 56 | candidate |
| 0.8177885 d | 156.7 | 2.17 | 4.912 | 275 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-518 b subtracted; 1,278,797 points over 1470.43 d, white noise 415.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.44171 d | 206.3 | 1.26 | 9.97 | 10 | threshold (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 24.5; odd/even depths differ by 6.3σ; odd/even depths differ by 5.4σ (315 and 92 ppm): an eclipsing binary at 182.8834 d?) |
| 60.22243 d | 125.1 | 1.87 | 9.264 | 20 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 9.8) |
| 98.76334 d | 166.6 | 1.73 | 9.235 | 12 | threshold (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 16.6; odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (118 and 226 ppm): an eclipsing binary at 197.5267 d?) |
| 72.81851 d | 145.6 | 1.57 | 9.166 | 17 | threshold (inconsistent depths: χ²/dof 19.2; odd/even depths differ by 3.7σ; odd/even depths differ by 3.9σ (94 and 219 ppm): an eclipsing binary at 145.6370 d?) |
| 5.518208 d | 29.96 | 2.64 | 8.516 | 207 | threshold (one transit deviates (epoch 160, 10.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

