# Kepler-1873

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009472074 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1873 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1254 | folded (SNR 24.9) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 2551 transits folded at one period: T0 2455694.42776 ± 0.000715, P 0.5588403 ± 9.49e-7 d, 222 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1873 b subtracted; 64,594 points over 1459.45 d, white noise 500.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.03812 d | 465.4 | 0.968 | 6.674 | 0 |  (0 transits with data) |
| 77.24929 d | 274.7 | 5.92 | 6.64 | 15 | residue (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 12, 7.0σ; another planet's transit or a gap's edge?)) |
| 72.26872 d | 308.9 | 3.66 | 6.36 | 17 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 13, 5.6σ; another planet's transit or a gap's edge?)) |
| 54.68941 d | 291.8 | 3.07 | 6.278 | 24 | residue (one transit deviates (epoch 9, 4.7σ; another planet's transit or a gap's edge?)) |
| 6.148324 d | 103.8 | 2.07 | 5.631 | 220 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

