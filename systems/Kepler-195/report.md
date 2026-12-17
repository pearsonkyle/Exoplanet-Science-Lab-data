# Kepler-195

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298837729 | 5 | 2 min | 79,494 | 2460313 to 2460559 |
| Kepler | kplr010656823 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-195 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 1.88) | — | — | — | — | — | — | — | not run |
| Kepler | 164 | folded (SNR 57.7) | — | 0.02444 +0.00197 −0.00125 | 88.21 +1.20 −1.29 | 0.525 +0.205 −0.327 | 16.86 +2.52 −3.29 | 3.316 +0.075 −0.052 | 597 +100 −60 | ok, 162 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 174 transits folded at one period: T0 2455693.72425 ± 0.00273, P 8.3078516 ± 0.0000539 d, 594 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-195 b folded, Kepler](figures/Kepler-195_b_kepler_fold.svg)

## Kepler-195 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 38 | folded (SNR 17) | — | 0.01926 +0.00195 −0.00124 | 89.39 +0.41 −0.54 | 0.598 +0.226 −0.358 | 55.96 +10.74 −15.13 | 3.865 +0.186 −0.192 | 371 +79 −46 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 43 transits folded at one period: T0 2455702.85137 ± 0.00312, P 34.0968061 ± 0.000253 d, 340 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-195 c folded, Kepler](figures/Kepler-195_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-195 b, Kepler-195 c subtracted; 79,022 points over 246.343 d, white noise 21460 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.6131 d | 4691 | 4.05 | 5.728 | 8 | candidate |
| 21.46512 d | 6653 | 2.23 | 5.47 | 6 | candidate |
| 6.149673 d | 5703 | 1.07 | 5.462 | 17 | candidate |
| 2.506116 d | 3110 | 1.23 | 5.151 | 44 | candidate |
| 3.06417 d | 3686 | 1.07 | 5.136 | 38 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-195 b, Kepler-195 c subtracted; 64,592 points over 1459.45 d, white noise 294 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.76716 d | 215.4 | 3.32 | 7.637 | 21 | threshold (one transit deviates (epoch 0, 6.4σ; another planet's transit or a gap's edge?)) |
| 24.96286 d | 149.7 | 2.34 | 7.279 | 54 | threshold (one transit deviates (epoch 1, 6.5σ; another planet's transit or a gap's edge?)) |
| 15.66129 d | 125.9 | 1.85 | 6.775 | 82 | alias |
| 8.313014 d | 67.16 | 2.99 | 6.448 | 165 | residue (inconsistent depths: χ²/dof 1.6) |
| 3.469543 d | 101.4 | 0.559 | 6.318 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

