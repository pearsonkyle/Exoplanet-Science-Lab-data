# Kepler-915

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159396818 | 10 | 30 min, 10 min, 2 min | 97,688 | 2458711 to 2460559 |
| Kepler | kplr009277896 | 18 | 29 min | 65,267 | 2454954 to 2456424 |

## Kepler-915 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 2.19) | — | — | — | — | — | — | — | not run |
| Kepler | 291 | folded (SNR 25.6) | — | 0.01015 +0.00023 −0.00025 | 85.42 +0.43 −0.43 | 0.699 +0.035 −0.038 | 8.76 +0.39 −0.36 | 2.925 +0.083 −0.057 | 103 +5 −5 | ok, 280 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 316 transits folded at one period: T0 2455688.23867 ± 0.00254, P 4.5948844 ± 0.0000274 d, 92.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-915 b folded, Kepler](figures/Kepler-915_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-915 b subtracted; 97,121 points over 1847.82 d, white noise 5013 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.9535 d | 3763 | 7.05 | 9.93 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 64.77601 d | 3498 | 6.49 | 9.52 | 3 | candidate (single event: one transit carries 71% of the SNR²) |
| 68.70146 d | 2805 | 7.05 | 9.431 | 4 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 16, -2.9σ; another planet's transit or a gap's edge?)) |
| 74.21278 d | 3274 | 7.7 | 9.317 | 2 | alias (single event: one transit carries 87% of the SNR²) |
| 95.9524 d | 2882 | 7.1 | 9.296 | 2 | alias (single event: one transit carries 80% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-915 b subtracted; 65,040 points over 1470.42 d, white noise 124.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.225368 d | 19.27 | 2.05 | 5.575 | 417 | candidate |
| 1.622016 d | 19.5 | 0.973 | 5.491 | 0 |  (0 transits with data) |
| 0.5693663 d | 12.38 | 0.838 | 5.471 | 0 |  (0 transits with data) |
| 1.701273 d | 24.79 | 0.598 | 5.372 | 0 |  (0 transits with data) |
| 3.259293 d | 23.42 | 1.26 | 5.31 | 216 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

