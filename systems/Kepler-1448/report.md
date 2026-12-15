# Kepler-1448

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298834402 | 5 | 2 min | 81,306 | 2460313 to 2460559 |
| Kepler | kplr012055539 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1448 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.77) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 16.4) | — | 0.01535 +0.00052 −0.00053 | 88.69 +0.24 −0.21 | 0.552 +0.066 −0.087 | 24.21 +1.04 −1.02 | 3.298 +0.109 −0.095 | 236 +16 −16 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 118 transits folded at one period: T0 2455694.53695 ± 0.00289, P 12.2706174 ± 0.0000841 d, 217 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1448 b folded, Kepler](figures/Kepler-1448_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1448 b subtracted; 80,831 points over 246.343 d, white noise 14260 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.51127 d | 4469 | 0.701 | 5.613 | 20 | candidate |
| 26.77907 d | 9218 | 0.993 | 5.36 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 8.900579 d | 2387 | 3.32 | 5.269 | 12 | candidate |
| 8.344518 d | 3164 | 1.36 | 4.999 | 16 | candidate |
| 28.27654 d | 5850 | 1.31 | 4.96 | 5 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1448 b subtracted; 64,584 points over 1459.45 d, white noise 288.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.64512 d | 194.6 | 2.97 | 6.758 | 26 | candidate (one transit deviates (epoch 24, 6.0σ; another planet's transit or a gap's edge?)) |
| 12.20829 d | 118.9 | 1.69 | 6.255 | 107 | residue |
| 5.588275 d | 115.4 | 0.762 | 6.148 | 0 |  (0 transits with data) |
| 0.7164542 d | 32.76 | 1.03 | 5.767 | 188 | candidate |
| 4.15401 d | 87.33 | 0.815 | 5.661 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

