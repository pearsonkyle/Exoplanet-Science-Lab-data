# Kepler-1820

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010874215 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-1820 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 34 | folded (SNR 14.1) | — | 0.02742 +0.00126 −0.00122 | 88.94 +0.12 −0.12 | 0.792 +0.037 −0.047 | 42.75 +2.90 −2.79 | 3.644 +0.189 −0.203 | 752 +71 −65 | ok, 34 windows |

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455699.02009 ± 0.00281, P 31.0326000 ± 0.000207 d, 602 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1820 b folded, Kepler](figures/Kepler-1820_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1820 b subtracted; 51,538 points over 1459.45 d, white noise 566.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.2046 d | 261.3 | 1.64 | 5.385 | 50 | candidate |
| 26.1788 d | 335.6 | 1.04 | 4.735 | 6 | candidate |
| 25.37678 d | 268.2 | 1.39 | 4.511 | 36 | candidate |
| 12.84085 d | 200.5 | 1.17 | 4.426 | 31 | alias |
| 28.07079 d | 220.3 | 1.98 | 4.358 | 39 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

