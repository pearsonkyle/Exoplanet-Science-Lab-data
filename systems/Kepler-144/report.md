# Kepler-144

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123409401 | 9 | 30 min, 2 min | 121,863 | 2458683 to 2460533 |
| Kepler | kplr007175184 | 17 | 29 min, 59 s | 99,683 | 2454954 to 2456424 |

## Kepler-144 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 2.43) | — | — | — | — | — | — | — | not run |
| Kepler | 207 | folded (SNR 33.2) | — | 0.01060 +0.00116 −0.00136 | 86.13 +0.51 −0.35 | 0.821 +0.053 −0.108 | 12.07 +0.46 −0.41 | 2.184 +0.468 −0.278 | 112 +26 −27 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 229 transits folded at one period: T0 2455690.11565 ± 0.00166, P 5.8852424 ± 0.0000231 d, 102 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-144 b folded, Kepler](figures/Kepler-144_b_kepler_fold.svg)

## Kepler-144 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.61) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | folded (SNR 27.2) | — | 0.01092 +0.00040 −0.00038 | 87.29 +0.14 −0.15 | 0.822 +0.021 −0.026 | 17.34 +0.58 −0.58 | 2.624 +0.121 −0.113 | 119 +9 −8 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 135 transits folded at one period: T0 2455685.98694 ± 0.00208, P 10.1045956 ± 0.0000494 d, 99.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-144 c folded, Kepler](figures/Kepler-144_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-144 b, Kepler-144 c subtracted; 121,294 points over 1849.75 d, white noise 2527 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7597716 d | 126.8 | 2.88 | 6.626 | 288 | candidate (one transit deviates (epoch 33, -3.8σ; another planet's transit or a gap's edge?)) |
| 54.69928 d | 948.3 | 3.14 | 6.093 | 4 | candidate |
| 95.72131 d | 858.6 | 4.44 | 5.836 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 83.4283 d | 1194 | 3.45 | 5.543 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 7.077716 d | 519.5 | 0.945 | 5.282 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-144 b, Kepler-144 c subtracted; 99,359 points over 1470.42 d, white noise 71.47 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.93161 d | 48.68 | 3.42 | 5.328 | 15 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 12, 5.4σ; another planet's transit or a gap's edge?)) |
| 36.99212 d | 30.18 | 3.48 | 5.254 | 37 | candidate |
| 19.08996 d | 24.56 | 2.9 | 5.142 | 62 | candidate |
| 1.636129 d | 16.24 | 0.45 | 4.997 | 16 | alias |
| 10.24007 d | 22.93 | 1.36 | 4.893 | 88 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

