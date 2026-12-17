# Kepler-380

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48132154 | 11 | 30 min, 10 min, 2 min | 84,033 | 2458683 to 2460559 |
| Kepler | kplr011121752 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-380 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 67 | not recovered (fold SNR 4.23) | — | — | — | — | — | — | — | not run |
| Kepler | 341 | folded (SNR 19.3) | — | 0.00941 +0.00042 −0.00035 | 86.78 +2.03 −2.10 | 0.511 +0.191 −0.301 | 9.03 +1.22 −1.50 | 2.881 +0.077 −0.045 | 89 +8 −6 | ok, 335 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 368 transits folded at one period: T0 2455695.39932 ± 0.00257, P 3.9308711 ± 0.000024 d, 84.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-380 b folded, Kepler](figures/Kepler-380_b_kepler_fold.svg)

## Kepler-380 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 175 | folded (SNR 16.5) | — | 0.01079 +0.00072 −0.00068 | 87.21 +1.33 −1.26 | 0.714 +0.116 −0.244 | 14.68 +3.72 −2.88 | 2.852 +0.094 −0.092 | 117 +16 −14 | ok, 170 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455694.93779 ± 0.00249, P 7.6300384 ± 0.0000451 d, 103 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-380 c folded, Kepler](figures/Kepler-380_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-380 b, Kepler-380 c subtracted; 83,561 points over 1875.84 d, white noise 5260 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.83677 d | 4261 | 8.01 | 10.55 | 3 | alias (single event: one transit carries 69% of the SNR²) |
| 91.25515 d | 4261 | 8.01 | 10.55 | 3 | alias (single event: one transit carries 69% of the SNR²) |
| 82.33128 d | 3810 | 5.67 | 10.33 | 5 | candidate (single event: one transit carries 61% of the SNR²) |
| 93.2426 d | 5222 | 4.42 | 10.05 | 3 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 11, -3.6σ; another planet's transit or a gap's edge?)) |
| 65.61517 d | 4714 | 5.22 | 9.952 | 3 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 16, -3.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-380 b, Kepler-380 c subtracted; 64,564 points over 1459.45 d, white noise 173.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.97677 d | 65.08 | 1.2 | 5.992 | 61 | candidate |
| 23.01456 d | 76.66 | 1.87 | 5.742 | 58 | alias |
| 3.609341 d | 41.51 | 0.737 | 4.932 | 0 |  (0 transits with data) |
| 2.593903 d | 32.76 | 0.803 | 4.829 | 0 |  (0 transits with data) |
| 3.325607 d | 26.39 | 1.56 | 4.793 | 396 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

