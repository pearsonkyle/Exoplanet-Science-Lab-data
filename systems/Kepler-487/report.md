# Kepler-487

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139158696 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr005972334 | 28 | 29 min, 59 s | 1,008,496 | 2454965 to 2456424 |

## Kepler-487 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | folded (SNR 9.56) | — | 0.13564 +0.00816 −0.00836 | 88.87 +0.31 −0.25 | 0.569 +0.098 −0.141 | 29.01 +1.62 −1.62 | 3.980 +0.188 −0.190 | 18399 +2280 −2198 | ok, 4 windows |
| Kepler | 59 | 59 | 0.67 | 0.11432 +0.00044 −0.00050 | 88.81 +0.03 −0.03 | 0.563 +0.011 −0.012 | 27.07 +0.22 −0.21 | 4.169 +0.010 −0.010 | 13069 +101 −114 | ok, 59 windows |

TESS: too shallow to time transit by transit; all 4 transits folded at one period: T0 2460525.26601 ± 0.0037, P 15.3587677 ± 0.00374 d, 17300 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 43 windows (the model integrates over the longer exposure).

**All missions on one line:** 59 times over 3.7 yr; T0 2455625.812152 ± 0.000075, P 15.35876850 ± 3.3e-6 d; χ²ᵣ 1.386, scatter 0.8321 min (median error 0.67 min). No flag.

No period stands out in the O − C.

Period change (not significant): -362.9 ± 591 ms/yr (ΔBIC 3.555).

![O − C of Kepler-487 b](figures/Kepler-487_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 60 times over 15.18 yr (Kepler 59, TESS 1): dP/dt 6.132 ± 356 ms/yr (ΔBIC 4.094). No flag.

![All published times of Kepler-487 b](figures/Kepler-487_b_baseline.svg)

![Kepler-487 b folded, TESS](figures/Kepler-487_b_tess_fold.svg)

![Kepler-487 b folded, Kepler](figures/Kepler-487_b_kepler_fold.svg)

## Kepler-487 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.08) | — | — | — | — | — | — | — | not run |
| Kepler | 24 | folded (SNR 17.3) | — | 0.01944 +0.00063 −0.00066 | 89.75 +0.16 −0.19 | 0.233 +0.155 −0.148 | 52.84 +1.89 −2.24 | 5.498 +0.151 −0.136 | 378 +25 −25 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 29 transits folded at one period: T0 2455692.78198 ± 0.00485, P 38.6520355 ± 0.000445 d, 383 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-487 c folded, Kepler](figures/Kepler-487_c_kepler_fold.svg)

## Kepler-487 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.21) | — | — | — | — | — | — | — | not run |
| Kepler | 366 | folded (SNR 57.7) | — | 0.02371 +0.00064 −0.00059 | 87.65 +1.39 −1.04 | 0.349 +0.127 −0.198 | 8.48 +0.41 −0.48 | 2.101 +0.044 −0.040 | 562 +31 −28 | ok, 100 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 397 transits folded at one period: T0 2455693.44672 ± 0.0018, P 2.4184079 ± 0.0000103 d, 572 ppm in the fold.

Kepler fit: 100 of 299 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-487 d folded, Kepler](figures/Kepler-487_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-487 b, Kepler-487 c, Kepler-487 d subtracted; 36,395 points over 52.6539 d, white noise 31940 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.339334 d | 11730 | 0.266 | 5.519 | 37 | candidate |
| 15.22864 d | 17460 | 1.43 | 5.452 | 3 | residue (single event: one transit carries 58% of the SNR²) |
| 0.6696884 d | 7959 | 0.278 | 5.378 | 73 | candidate |
| 5.765588 d | 18720 | 0.399 | 5.316 | 9 | candidate |
| 0.7426763 d | 9469 | 0.2 | 5.23 | 68 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-487 b, Kepler-487 c, Kepler-487 d subtracted; 1,005,938 points over 1459.46 d, white noise 1700 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Listed: 0.7086201 d (153.8 ppm, SNR 26.09, 1249 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7086201 d | 153.8 | 1.61 | 26.09 | 1249 | threshold |
| 1.417242 d | 160.7 | 1.46 | 18.41 | 623 | alias (secondary eclipse at phase 0.493, 96% of the transit's depth (SNR 17.6): a companion that bright is a star (eclipsing binary)) |
| 2.125871 d | 169.1 | 1.54 | 16.25 | 419 | alias (secondary eclipse at phase 0.337, 88% of the transit's depth (SNR 14.2): a companion that bright is a star (eclipsing binary)) |
| 2.834478 d | 178.5 | 1.37 | 14.02 | 298 | alias (secondary eclipse at phase 0.251, 94% of the transit's depth (SNR 12.9): a companion that bright is a star (eclipsing binary)) |
| 3.543127 d | 182 | 1.54 | 13.46 | 245 | alias (secondary eclipse at phase 0.603, 81% of the transit's depth (SNR 10.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

