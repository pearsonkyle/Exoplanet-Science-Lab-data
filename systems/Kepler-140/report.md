# Kepler-140

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158487888 | 12 | 30 min, 10 min, 2 min | 85,463 | 2458683 to 2460559 |
| Kepler | kplr009881662 | 19 | 29 min, 59 s | 228,084 | 2454954 to 2456424 |

## Kepler-140 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 92 | not recovered (fold SNR 4.46) | — | — | — | — | — | — | — | not run |
| Kepler | 369 | folded (SNR 52.6) | — | 0.01160 +0.00075 −0.00040 | 86.26 +2.29 −2.82 | 0.465 +0.215 −0.270 | 7.12 +0.76 −1.20 | 3.151 +0.071 −0.069 | 134 +18 −9 | ok, 366 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 409 transits folded at one period: T0 2455689.05998 ± 0.00259, P 3.2542718 ± 0.0000198 d, 141 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-140 b folded, Kepler](figures/Kepler-140_b_kepler_fold.svg)

## Kepler-140 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.38) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 13 | 26.8 | 0.01355 +0.00060 −0.00054 | 89.55 +0.27 −0.27 | 0.547 +0.172 −0.302 | 69.88 +9.48 −12.20 | 8.583 +0.278 −0.324 | 184 +17 −14 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.38; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 3.8 yr; T0 2455753.421583 ± 0.005120, P 91.35004490 ± 1.1e-3 d; χ²ᵣ 0.7365, scatter 28.78 min (median error 26.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): -175100 ± 164000 ms/yr (ΔBIC 1.427).

![O − C of Kepler-140 c](figures/Kepler-140_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-140 c folded, Kepler](figures/Kepler-140_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-140 b, Kepler-140 c subtracted; 84,963 points over 1875.84 d, white noise 3114 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.12926 d | 24560 | 1.68 | 22.62 | 1 | unstable (1 transit with data; odd/even depths differ by 12.8σ (19177 and 60007 ppm): an eclipsing binary at 176.2585 d?) |
| 91.68559 d | 9546 | 1.97 | 15.24 | 3 | residue (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 65.5) |
| 85.49816 d | 11200 | 1.8 | 14.38 | 2 | unstable (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 12, -6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.3σ; odd/even depths differ by 9.3σ (18251 and 3875 ppm): an eclipsing binary at 170.9963 d?) |
| 96.58552 d | 8681 | 1.82 | 13.63 | 3 | unstable (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 3, 8.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.6σ (11242 and 2442 ppm): an eclipsing binary at 193.1710 d?) |
| 95.41668 d | 3516 | 4.56 | 12.47 | 5 | unstable (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 48.7) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-140 b, Kepler-140 c subtracted; 227,480 points over 1470.42 d, white noise 104 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.997056 d | 26.07 | 1.28 | 6.103 | 196 | alias |
| 12.36838 d | 35.51 | 2.1 | 6.004 | 104 | alias |
| 66.62125 d | 62.17 | 3.99 | 5.986 | 18 | candidate (one transit deviates (epoch 15, 4.3σ; another planet's transit or a gap's edge?)) |
| 6.236943 d | 17.29 | 4.25 | 5.818 | 201 | candidate |
| 2.184165 d | 17.27 | 1.28 | 5.458 | 355 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

