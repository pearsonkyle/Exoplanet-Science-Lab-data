# Kepler-1329

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 47977416 | 5 | 2 min | 79,792 | 2460313 to 2460559 |
| Kepler | kplr010842192 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1329 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.57) | — | — | — | — | — | — | — | not run |
| Kepler | 149 | folded (SNR 21.1) | — | 0.02824 +0.00100 −0.00103 | 88.59 +0.18 −0.19 | 0.623 +0.058 −0.064 | 25.25 +1.01 −1.01 | 2.310 +0.096 −0.094 | 797 +58 −57 | ok, 146 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 155 transits folded at one period: T0 2455692.58686 ± 0.00191, P 9.3365106 ± 0.0000424 d, 710 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1329 b folded, Kepler](figures/Kepler-1329_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1329 b subtracted; 79,310 points over 246.346 d, white noise 41380 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.86466 d | 36100 | 1.41 | 6.586 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 61.03176 d | 38960 | 1.29 | 6.07 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 2.213999 d | 13480 | 0.323 | 5.744 | 47 | candidate |
| 19.29573 d | 40330 | 0.301 | 5.449 | 5 | candidate (single event: one transit carries 53% of the SNR²) |
| 27.442 d | 20510 | 1.41 | 5.42 | 5 | alias (single event: one transit carries 50% of the SNR²; one transit deviates (epoch 8, 2.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1329 b subtracted; 64,591 points over 1459.45 d, white noise 771.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.25258 d | 459.6 | 2.54 | 7.254 | 35 | threshold (one transit deviates (epoch 1, 4.1σ; another planet's transit or a gap's edge?)) |
| 94.05119 d | 768 | 2.5 | 6.716 | 12 | candidate (single event: one transit carries 55% of the SNR²) |
| 10.24073 d | 245.2 | 2.02 | 6.47 | 127 | unstable |
| 1.600697 d | 162.9 | 0.592 | 5.982 | 0 |  (0 transits with data) |
| 1.146468 d | 177.2 | 0.34 | 5.82 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

