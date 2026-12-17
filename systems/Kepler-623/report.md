# Kepler-623

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272842291 | 2 | 2 min | 32,089 | 2460507 to 2460559 |
| Kepler | kplr010353968 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-623 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.55) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 57) | — | 0.03079 +0.00074 −0.00106 | 87.99 +0.46 −0.35 | 0.678 +0.058 −0.102 | 19.37 +1.96 −1.47 | 2.782 +0.050 −0.047 | 948 +46 −64 | ok, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 131 transits folded at one period: T0 2455691.66707 ± 0.00235, P 9.0709819 ± 0.0000506 d, 892 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-623 b folded, Kepler](figures/Kepler-623_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-623 b subtracted; 31,899 points over 52.6542 d, white noise 21900 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.297104 d | 12620 | 0.292 | 5.464 | 14 | candidate |
| 3.940641 d | 7339 | 0.925 | 4.988 | 11 | candidate |
| 19.39203 d | 13050 | 1.58 | 4.981 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 1.313198 d | 4207 | 0.819 | 4.874 | 36 | alias |
| 3.398513 d | 6516 | 0.884 | 4.718 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-623 b subtracted; 51,564 points over 1459.45 d, white noise 337.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.78863 d | 294.2 | 1.91 | 6.656 | 21 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 19, 6.1σ; another planet's transit or a gap's edge?)) |
| 88.32024 d | 431.7 | 1.3 | 6.307 | 6 | candidate |
| 60.26376 d | 320.8 | 1.59 | 6.158 | 15 | candidate (one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?)) |
| 74.69352 d | 264 | 2.38 | 5.887 | 16 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 13, 6.6σ; another planet's transit or a gap's edge?)) |
| 99.45989 d | 270.3 | 3.1 | 5.783 | 11 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 0, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

