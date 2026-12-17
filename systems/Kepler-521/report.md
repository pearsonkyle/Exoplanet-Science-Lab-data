# Kepler-521

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268302011 | 9 | 30 min, 10 min, 2 min | 87,579 | 2458683 to 2460559 |
| Kepler | kplr008121310 | 37 | 29 min, 59 s | 1,375,483 | 2454965 to 2456391 |

## Kepler-521 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 54 | 51 | 7.08 | 0.02014 +0.00019 −0.00021 | 89.15 +0.36 −0.27 | 0.332 +0.089 −0.134 | 22.41 +0.86 −0.84 | 7.306 +0.025 −0.027 | 406 +8 −8 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 39 windows (the model integrates over the longer exposure).

**All missions on one line:** 51 times over 3.8 yr; T0 2455772.227040 ± 0.000762, P 22.20806568 ± 4.4e-5 d; χ²ᵣ 1.639, scatter 10.93 min (median error 7.08 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2606 ± 6580 ms/yr (ΔBIC 3.675).

![O − C of Kepler-521 b](figures/Kepler-521_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-521 b folded, Kepler](figures/Kepler-521_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-521 b subtracted; 87,161 points over 1875.84 d, white noise 3648 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.89258 d | 51420 | 0.364 | 22.56 | 1 | threshold (1 transit with data) |
| 51.55064 d | 25240 | 0.561 | 17.01 | 0 |  (0 transits with data) |
| 96.97509 d | 8590 | 4.58 | 13.01 | 2 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 8.1σ (3444 and 14242 ppm): an eclipsing binary at 193.9502 d?) |
| 64.41872 d | 5697 | 4.18 | 12.21 | 4 | threshold (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 49.9; odd/even depths differ by 10.1σ; odd/even depths differ by 10.3σ (3186 and 15048 ppm): an eclipsing binary at 128.8374 d?) |
| 83.58823 d | 6839 | 4.97 | 11.85 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.7σ; odd/even depths differ by 9.7σ (2262 and 13674 ppm): an eclipsing binary at 167.1765 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-521 b subtracted; 1,371,257 points over 1426.42 d, white noise 546.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.50625 d | 36.19 | 5.02 | 7.048 | 109 | candidate |
| 69.69517 d | 75.57 | 5.38 | 6.461 | 20 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 9, 6.2σ; another planet's transit or a gap's edge?)) |
| 3.861873 d | 32.06 | 0.947 | 5.533 | 244 | alias |
| 5.31394 d | 35.3 | 1.14 | 5.527 | 194 | candidate |
| 15.25937 d | 35.55 | 4.32 | 5.473 | 79 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

