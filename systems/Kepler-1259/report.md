# Kepler-1259

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010028535 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-1259 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1594 | folded (SNR 34.5) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 1720 transits folded at one period: T0 2455694.37393 ± 0.000905, P 0.6630872 ± 0.00000142 d, 276 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1259 b subtracted; 51,569 points over 1459.45 d, white noise 408.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6449087 d | 34.96 | 4.25 | 8.337 | 1665 | unstable (one transit deviates (epoch 286, -7.4σ; another planet's transit or a gap's edge?)) |
| 0.6272501 d | 34.45 | 3.89 | 7.892 | 1709 | unstable (one transit deviates (epoch 306, 7.8σ; another planet's transit or a gap's edge?)) |
| 0.7033691 d | 38.77 | 3.43 | 7.866 | 1523 | unstable (one transit deviates (epoch 707, 6.7σ; another planet's transit or a gap's edge?)) |
| 23.21426 d | 113.6 | 8.45 | 7.039 | 48 | candidate |
| 1.406716 d | 50.13 | 3.06 | 6.763 | 758 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

