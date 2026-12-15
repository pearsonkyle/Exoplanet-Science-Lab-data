# Kepler-1642

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273036122 | 9 | 30 min, 2 min | 132,151 | 2458683 to 2460559 |
| Kepler | kplr007908367 | 1 | 29 min | 3,534 | 2456305 to 2456391 |

## Kepler-1642 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 4.48) | — | — | — | — | — | — | — | not run |
| Kepler | 6 | 6 | 3.79 | 0.03713 +0.00097 −0.00094 | 88.40 +0.13 −0.12 | 0.750 +0.029 −0.037 | 26.93 +1.03 −1.04 | 2.483 +0.083 −0.066 | 1379 +73 −69 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.48; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 0.2 yr; T0 2456346.378516 ± 0.001090, P 12.20652181 ± 5.1e-4 d; χ²ᵣ 0.02276, scatter 0.4741 min (median error 3.79 min). No flag.

![O − C of Kepler-1642 b](figures/Kepler-1642_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1642 b folded, Kepler](figures/Kepler-1642_b_kepler_fold.svg)

## Kepler-1642 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 2.51) | — | — | — | — | — | — | — | not run |
| Kepler | 10 | 7 | 6.29 | 0.03134 +0.00110 −0.00116 | 87.92 +0.24 −0.22 | 0.655 +0.047 −0.064 | 17.97 +0.71 −0.68 | 2.258 +0.096 −0.089 | 982 +70 −71 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.51; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.2 yr; T0 2456358.417078 ± 0.001660, P 6.65099725 ± 5.4e-4 d; χ²ᵣ 0.5928, scatter 4.541 min (median error 6.29 min). No flag.

![O − C of Kepler-1642 c](figures/Kepler-1642_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1642 c folded, Kepler](figures/Kepler-1642_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1642 b, Kepler-1642 c subtracted; 131,648 points over 1875.84 d, white noise 11250 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.50605 d | 20160 | 1.01 | 8.17 | 1 |  (1 transit with data) |
| 77.91395 d | 16270 | 1.41 | 7.774 | 2 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 0, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.8σ (12155 and 66278 ppm): an eclipsing binary at 155.8279 d?) |
| 54.53977 d | 16270 | 1.41 | 7.774 | 2 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 0, 6.5σ; another planet's transit or a gap's edge?)) |
| 74.37241 d | 9567 | 1.41 | 7.281 | 3 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (5288 and 16275 ppm): an eclipsing binary at 148.7448 d?) |
| 72.99438 d | 7051 | 4.24 | 7.054 | 2 | alias (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1642 b, Kepler-1642 c subtracted; 3,521 points over 85.8003 d, white noise 191.3 ppm; periods 0.5 to 42.9 d; the periodogram's noise floor is SNR 3.36. Listed: 29.60325 d (666.5 ppm, SNR 8.26, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.60325 d | 666.5 | 3.57 | 8.26 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 30.06609 d | 569.9 | 3.59 | 7.901 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 24.14463 d | 457.6 | 4.08 | 7.336 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 26.79011 d | 396.4 | 6.05 | 6.91 | 2 | residue (single event: one transit carries 67% of the SNR²) |
| 12.03728 d | 257.7 | 4.48 | 6.207 | 6 | residue (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 5, 4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

