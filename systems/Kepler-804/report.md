# Kepler-804

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275573295 | 10 | 30 min, 10 min, 2 min | 90,107 | 2458683 to 2460559 |
| Kepler | kplr008628758 | 18 | 29 min, 59 s | 239,798 | 2454965 to 2456424 |

## Kepler-804 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 79 | folded (SNR 42.6) | — | 0.01582 +0.00026 −0.00025 | 89.55 +0.30 −0.34 | 0.179 +0.126 −0.120 | 22.99 +0.43 −0.66 | 4.762 +0.058 −0.053 | 250 +8 −8 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 89 transits folded at one period: T0 2455689.93084 ± 0.00415, P 14.3745781 ± 0.000142 d, 257 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-804 b folded, Kepler](figures/Kepler-804_b_kepler_fold.svg)

## Kepler-804 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 14.2) | — | 0.00893 +0.00029 −0.00033 | 89.44 +0.38 −0.48 | 0.171 +0.139 −0.115 | 17.42 +0.49 −0.56 | 4.183 +0.121 −0.131 | 80 +5 −6 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 131 transits folded at one period: T0 2455698.70587 ± 0.00356, P 9.6519269 ± 0.0000817 d, 75.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-804 c folded, Kepler](figures/Kepler-804_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-804 b, Kepler-804 c subtracted; 89,657 points over 1875.84 d, white noise 5620 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.7. Listed: 82.55853 d (29130 ppm, SNR 13.35, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.55853 d | 29130 | 0.495 | 13.35 | 2 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 13, 5.2σ; another planet's transit or a gap's edge?)) |
| 95.20315 d | 11850 | 2.02 | 9.327 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 90.59147 d | 11260 | 1.44 | 8.845 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 92.7541 d | 10610 | 1.85 | 8.794 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 85.18176 d | 8571 | 2.19 | 8.662 | 3 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 13, -3.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-804 b, Kepler-804 c subtracted; 238,888 points over 1459.46 d, white noise 156.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.0102 d | 66.54 | 4.43 | 5.776 | 25 | candidate |
| 2.121075 d | 39.67 | 0.526 | 5.618 | 61 | alias |
| 6.374083 d | 38.85 | 1.58 | 5.518 | 180 | alias |
| 3.236192 d | 36.98 | 0.831 | 5.314 | 38 | alias |
| 3.867269 d | 38.63 | 0.881 | 5.287 | 32 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

