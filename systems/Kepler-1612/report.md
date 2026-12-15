# Kepler-1612

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009216775 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1612 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 347 | folded (SNR 11.3) | — | 0.00990 +0.00046 −0.00048 | 88.56 +0.84 −0.80 | 0.297 +0.151 −0.175 | 11.69 +0.44 −0.44 | 2.455 +0.109 −0.119 | 98 +9 −9 | ok, 325 windows |

Kepler: too shallow to time transit by transit; all 370 transits folded at one period: T0 2455694.60194 ± 0.00226, P 3.9179151 ± 0.000021 d, 89.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1612 b folded, Kepler](figures/Kepler-1612_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1612 b subtracted; 64,565 points over 1459.45 d, white noise 289.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.14068 d | 300.8 | 1.44 | 7.073 | 16 | alias (odd/even depths differ by 4.1σ (448 and 97 ppm): an eclipsing binary at 120.2814 d?) |
| 77.41284 d | 292.6 | 1.68 | 6.784 | 17 | candidate |
| 19.94985 d | 141.5 | 1.5 | 6.156 | 64 | candidate (one transit deviates (epoch 52, 7.9σ; another planet's transit or a gap's edge?)) |
| 1.919572 d | 91.39 | 0.294 | 5.622 | 0 |  (0 transits with data) |
| 0.6876025 d | 49.62 | 0.325 | 5.38 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

