# Kepler-1715

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138431008 | 10 | 30 min, 2 min, 10 min | 103,911 | 2458683 to 2460559 |
| Kepler | kplr006291837 | 40 | 29 min, 59 s | 1,414,694 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 3.167 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 3.882 mmag (an upper bound).

## Kepler-1715 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.54) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | 36 | 5.51 | 0.02566 +0.00058 −0.00096 | 88.56 +0.30 −0.18 | 0.749 +0.039 −0.083 | 29.74 +3.55 −2.01 | 6.416 +0.061 −0.069 | 658 +30 −49 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.54; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 28 windows (the model integrates over the longer exposure).

**All missions on one line:** 36 times over 3.9 yr; T0 2455768.067179 ± 0.003130, P 35.59737026 ± 2.8e-4 d; χ²ᵣ 24.11, scatter 27.28 min (median error 5.51 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 610.67 d, half-amplitude 34.96 ± 1.38 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.37e-9.

![O − C of Kepler-1715 b](figures/Kepler-1715_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1715 b folded, Kepler](figures/Kepler-1715_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1715 b subtracted; 103,453 points over 1875.82 d, white noise 1649 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.79645 d | 1675 | 4.45 | 6.965 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 89.15248 d | 1550 | 5.25 | 6.618 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 61.38033 d | 1082 | 3.76 | 6.475 | 5 | alias |
| 82.6922 d | 1559 | 4.45 | 6.34 | 2 | alias (single event: one transit carries 51% of the SNR²) |
| 92.06977 d | 1071 | 4.43 | 6.251 | 4 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1715 b subtracted; 1,409,576 points over 1470.43 d, white noise 373.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.976575 d | 10.33 | 17.3 | 7.565 | 660 | alias (inconsistent depths: χ²/dof 1.2) |
| 5.930417 d | 14.81 | 16.3 | 6.106 | 221 | alias (inconsistent depths: χ²/dof 1.5) |
| 2.005035 d | 9.092 | 14.7 | 6.082 | 646 | alias (inconsistent depths: χ²/dof 1.3) |
| 26.60316 d | 66.81 | 1.45 | 5.929 | 47 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 30, 10.3σ; another planet's transit or a gap's edge?)) |
| 3.922728 d | 13.56 | 12 | 5.876 | 326 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1715 b subtracted; 1,513,719 points over 5605.67 d, white noise 375 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.976959 d | 13.13 | 4.59 | 6.071 | 774 | alias |
| 59.27284 d | 79.48 | 3.18 | 6.029 | 26 | candidate |
| 6.048599 d | 31.73 | 1.3 | 5.961 | 234 | candidate |
| 26.60369 d | 58.04 | 1.88 | 5.805 | 57 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 30, 9.4σ; another planet's transit or a gap's edge?)) |
| 11.8616 d | 25.42 | 8.3 | 5.775 | 131 | residue (one transit deviates (epoch 58, -3.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

