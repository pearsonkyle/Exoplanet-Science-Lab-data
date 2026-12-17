# Kepler-1976

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26584326 | 4 | 2 min | 67,799 | 2460313 to 2460559 |
| Kepler | kplr011138155 | 17 | 29 min, 59 s | 98,725 | 2454965 to 2456424 |

## Kepler-1976 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | folded (SNR 10.9) | — | 0.25479 +0.07312 −0.07547 | 84.97 +0.58 −0.53 | 1.034 +0.093 −0.107 | 11.82 +0.60 −0.61 | 2.299 +0.127 −0.114 | 64919 +42610 −32762 | ok, 20 windows |
| Kepler | 255 | 254 | 1.06 | 0.10500 +0.00057 −0.00057 | 85.85 +0.10 −0.10 | 0.851 +0.009 −0.009 | 11.75 +0.16 −0.16 | 2.279 +0.011 −0.010 | 11025 +120 −118 | ok, 254 windows |

TESS: too shallow to time transit by transit; all 22 transits folded at one period: T0 2460435.71458 ± 0.00154, P 4.9591151 ± 0.000107 d, 17800 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 254 times over 4.0 yr; T0 2455654.929303 ± 0.000059, P 4.95931938 ± 7.3e-7 d; χ²ᵣ 1.521, scatter 1.429 min (median error 1.06 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1065.7 d, half-amplitude 1.063 ± 0.0988 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.37e-17.

![O − C of Kepler-1976 b](figures/Kepler-1976_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1976 b folded, TESS](figures/Kepler-1976_b_tess_fold.svg)

![Kepler-1976 b folded, Kepler](figures/Kepler-1976_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1976 b subtracted; 67,427 points over 246.343 d, white noise 43720 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.90943 d | 10070 | 2.32 | 6.748 | 16 | candidate |
| 6.132128 d | 13590 | 0.985 | 5.404 | 15 | unstable (single event: one transit carries 59% of the SNR²) |
| 20.48344 d | 12650 | 2.98 | 5.377 | 5 | candidate (single event: one transit carries 77% of the SNR²) |
| 12.82235 d | 12980 | 1.82 | 5.341 | 8 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 2, 3.9σ; another planet's transit or a gap's edge?)) |
| 1.304522 d | 2461 | 5.51 | 5.296 | 77 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1976 b subtracted; 98,385 points over 1459.46 d, white noise 361.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.832113 d | 104.9 | 0.362 | 5.832 | 13 | alias |
| 1.347287 d | 72.74 | 0.425 | 5.087 | 20 | alias |
| 1.003575 d | 48.5 | 0.698 | 5.057 | 26 | candidate |
| 4.691152 d | 91.88 | 0.903 | 4.991 | 5 | residue (one transit deviates (epoch 311, 4.3σ; another planet's transit or a gap's edge?)) |
| 0.7588084 d | 50.84 | 0.459 | 4.956 | 35 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

