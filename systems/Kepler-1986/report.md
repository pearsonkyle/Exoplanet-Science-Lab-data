# Kepler-1986

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007285757 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1986 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 70 | folded (SNR 11.1) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455686.54937 ± 0.00154, P 19.5489055 ± 0.0000724 d, 440 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1986 b subtracted; 64,571 points over 1459.45 d, white noise 551.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.418336 d | 165.2 | 2.61 | 8.501 | 185 | threshold |
| 14.83688 d | 173.7 | 2.57 | 6.218 | 92 | alias |
| 3.709173 d | 83.03 | 2.54 | 5.93 | 363 | alias (odd/even depths differ by 6.2σ; odd/even depths differ by 5.7σ (8 and 168 ppm): an eclipsing binary at 7.4183 d?) |
| 6.10624 d | 182.1 | 0.78 | 5.61 | 0 |  (0 transits with data) |
| 97.92422 d | 323.6 | 3.93 | 5.589 | 14 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

