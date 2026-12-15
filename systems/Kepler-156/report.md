# Kepler-156

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122374620 | 2 | 2 min | 34,848 | 2460313 to 2460533 |
| Kepler | kplr002438264 | 20 | 29 min, 59 s | 274,622 | 2454965 to 2456424 |

## Kepler-156 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.27) | — | — | — | — | — | — | — | not run |
| Kepler | 249 | folded (SNR 59.9) | — | 0.02721 +0.00077 −0.00070 | 86.87 +0.18 −0.18 | 0.795 +0.020 −0.020 | 14.54 +0.51 −0.49 | 1.700 +0.035 −0.034 | 740 +42 −37 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 274 transits folded at one period: T0 2455695.19530 ± 0.00134, P 4.9734445 ± 0.0000158 d, 655 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-156 b folded, Kepler](figures/Kepler-156_b_kepler_fold.svg)

## Kepler-156 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.5) | — | — | — | — | — | — | — | not run |
| Kepler | 80 | 74 | 8.77 | 0.02802 +0.00040 −0.00042 | 89.71 +0.19 −0.22 | 0.161 +0.116 −0.102 | 31.30 +0.60 −0.77 | 3.923 +0.058 −0.044 | 785 +23 −23 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.5; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 74 times over 3.9 yr; T0 2455647.206442 ± 0.000760, P 15.90686777 ± 3.0e-5 d; χ²ᵣ 1.358, scatter 12.56 min (median error 8.77 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4271 ± 4680 ms/yr (ΔBIC 3.173).

![O − C of Kepler-156 c](figures/Kepler-156_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-156 c folded, Kepler](figures/Kepler-156_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-156 b, Kepler-156 c subtracted; 34,635 points over 220.276 d, white noise 17570 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.027077 d | 2835 | 1.04 | 5.512 | 49 | candidate |
| 3.724419 d | 5434 | 0.938 | 5.468 | 14 | alias |
| 0.9613145 d | 6917 | 0.162 | 5.453 | 50 | candidate |
| 7.448562 d | 8396 | 0.851 | 5.269 | 6 | alias |
| 0.750897 d | 3714 | 0.387 | 5.159 | 65 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-156 b, Kepler-156 c subtracted; 273,847 points over 1459.45 d, white noise 243.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.65009 d | 302.7 | 3.15 | 9.903 | 14 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 7, 18.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.8σ (537 and 116 ppm): an eclipsing binary at 169.3002 d?) |
| 91.10308 d | 278.6 | 4.08 | 9.877 | 13 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 6, 19.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.7σ (114 and 493 ppm): an eclipsing binary at 182.2062 d?) |
| 63.25711 d | 206.3 | 3.48 | 8.542 | 20 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 9, 19.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 5.9σ (348 and 63 ppm): an eclipsing binary at 126.5142 d?) |
| 36.717 d | 198.7 | 2.14 | 8.276 | 34 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 17, 17.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (333 and 93 ppm): an eclipsing binary at 73.4340 d?) |
| 28.91177 d | 123.1 | 3.42 | 7.418 | 44 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 21, 20.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

