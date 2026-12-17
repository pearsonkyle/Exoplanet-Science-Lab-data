# Kepler-66

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009836149 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-66 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 75 | folded (SNR 31.8) | — | 0.02667 +0.00060 −0.00052 | 88.56 +0.15 −0.14 | 0.734 +0.032 −0.038 | 29.21 +1.67 −1.49 | 3.343 +0.060 −0.048 | 711 +32 −28 | ok, 75 windows |

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455697.93674 ± 0.00285, P 17.8159206 ± 0.00012 d, 615 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-66 b folded, Kepler](figures/Kepler-66_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-66 b subtracted; 64,536 points over 1459.45 d, white noise 352.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.13009 d | 210 | 7.85 | 8.091 | 17 | residue (inconsistent depths: χ²/dof 8.9; odd/even depths differ by 3.4σ; odd/even depths differ by 3.1σ (126 and 292 ppm): an eclipsing binary at 178.2602 d?) |
| 86.82226 d | 301.6 | 3.79 | 7.751 | 16 | candidate (one transit deviates (epoch 5, 3.6σ; another planet's transit or a gap's edge?)) |
| 21.02188 d | 68.08 | 17 | 7.151 | 62 | candidate (inconsistent depths: χ²/dof 3.1) |
| 10.34898 d | 65.89 | 8.06 | 6.955 | 130 | candidate |
| 10.52145 d | 82.45 | 5.06 | 6.912 | 125 | candidate (inconsistent depths: χ²/dof 2.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

