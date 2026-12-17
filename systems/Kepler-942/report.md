# Kepler-942

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271349932 | 9 | 30 min, 2 min | 133,440 | 2458683 to 2460559 |
| Kepler | kplr008242434 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-942 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.63) | — | — | — | — | — | — | — | not run |
| Kepler | 30 | 30 | 4.95 | 0.02533 +0.00047 −0.00048 | 89.74 +0.13 −0.10 | 0.302 +0.099 −0.148 | 66.20 +2.14 −2.24 | 5.080 +0.063 −0.064 | 642 +24 −24 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.63; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 30 times over 3.8 yr; T0 2455652.020911 ± 0.000895, P 44.96404319 ± 9.1e-5 d; χ²ᵣ 2.034, scatter 9.464 min (median error 4.95 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 266.3 ± 15800 ms/yr (ΔBIC 3.401).

![O − C of Kepler-942 b](figures/Kepler-942_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-942 b folded, Kepler](figures/Kepler-942_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-942 b subtracted; 132,948 points over 1875.84 d, white noise 4177 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5661275 d | 575.5 | 1.22 | 12.04 | 358 | threshold (secondary eclipse at phase 0.254, 70% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 0.7076634 d | 527.9 | 1.21 | 9.848 | 280 | threshold (one transit deviates (epoch 26, 3.9σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.393, 98% of the transit's depth (SNR 9.7): a companion that bright is a star (eclipsing binary)) |
| 1.41754 d | 683.9 | 1.29 | 9.416 | 151 | threshold |
| 0.8498571 d | 420.3 | 2.02 | 9.328 | 275 | threshold (secondary eclipse at phase 0.676, 97% of the transit's depth (SNR 9.0): a companion that bright is a star (eclipsing binary)) |
| 1.133145 d | 487.1 | 1.8 | 8.888 | 209 | threshold (one transit deviates (epoch 22, 14.6σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.739, 84% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-942 b subtracted; 65,025 points over 1470.42 d, white noise 106.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Listed: 61.66537 d (102.3 ppm, SNR 8.942, 15 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.66537 d | 102.3 | 3.85 | 8.942 | 15 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 12, 15.7σ; another planet's transit or a gap's edge?)) |
| 95.57478 d | 97.89 | 3.58 | 8.505 | 15 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 8, 15.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.5σ (44 and 171 ppm): an eclipsing binary at 191.1496 d?) |
| 85.05713 d | 101.5 | 3.49 | 8.478 | 15 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 9, 15.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 4.9σ (168 and 50 ppm): an eclipsing binary at 170.1143 d?) |
| 92.5308 d | 100.1 | 4.79 | 8.461 | 11 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 8, 15.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.5σ (43 and 174 ppm): an eclipsing binary at 185.0616 d?) |
| 77.19144 d | 93.45 | 3.38 | 8.379 | 18 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 10, 14.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (49 and 133 ppm): an eclipsing binary at 154.3829 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

