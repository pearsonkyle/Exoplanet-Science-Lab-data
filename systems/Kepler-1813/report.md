# Kepler-1813

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 424864367 | 5 | 2 min | 87,229 | 2459391 to 2460559 |
| Kepler | kplr011030475 | 27 | 29 min, 59 s | 680,367 | 2454965 to 2456424 |

## Kepler-1813 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 440 | folded (SNR 18.9) | — | 0.01884 +0.00122 −0.00137 | 85.89 +0.67 −0.59 | 0.719 +0.063 −0.091 | 10.01 +0.63 −0.59 | 1.561 +0.128 −0.119 | 355 +47 −50 | ok, 78 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 474 transits folded at one period: T0 2455695.15450 ± 0.0015, P 2.8181523 ± 0.00001 d, 258 ppm in the fold.

Kepler fit: 78 of 155 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1813 b folded, Kepler](figures/Kepler-1813_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1813 b subtracted; 86,872 points over 1168.55 d, white noise 33750 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 5.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.30606 d | 25790 | 1.61 | 7.419 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 48.20404 d | 25790 | 1.61 | 7.419 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 80.34007 d | 25740 | 1.61 | 7.411 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 55.62005 d | 25720 | 1.61 | 7.407 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 60.25505 d | 25670 | 1.61 | 7.397 | 2 | alias (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1813 b subtracted; 678,410 points over 1459.46 d, white noise 459.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Listed: 0.7619626 d (150.2 ppm, SNR 17.45, 1235 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7619626 d | 150.2 | 1.3 | 17.45 | 1235 | threshold (inconsistent depths: χ²/dof 1.3) |
| 1.523927 d | 168.6 | 1.18 | 13.23 | 490 | alias (secondary eclipse at phase 0.500, 87% of the transit's depth (SNR 11.4): a companion that bright is a star (eclipsing binary)) |
| 2.285899 d | 171.3 | 1.24 | 11.16 | 363 | alias (secondary eclipse at phase 0.667, 84% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 3.04784 d | 174 | 1.21 | 9.781 | 264 | alias (one transit deviates (epoch 344, 8.7σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.251, 93% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 3.809871 d | 187.5 | 1.3 | 9.73 | 244 | alias (one transit deviates (epoch 275, 10.4σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.400, 78% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

