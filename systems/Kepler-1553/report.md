# Kepler-1553

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003955817 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1553 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 320 | folded (SNR 13.4) | — | 0.01234 +0.00046 −0.00047 | 89.26 +0.51 −0.63 | 0.167 +0.143 −0.113 | 12.97 +0.43 −0.43 | 2.477 +0.081 −0.086 | 152 +12 −11 | ok, 308 windows |

Kepler: too shallow to time transit by transit; all 340 transits folded at one period: T0 2455693.51683 ± 0.00213, P 4.2426259 ± 0.0000214 d, 146 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1553 b folded, Kepler](figures/Kepler-1553_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1553 b subtracted; 64,590 points over 1459.45 d, white noise 394.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.79793 d | 315.2 | 1.53 | 5.876 | 21 | candidate |
| 3.172352 d | 127.3 | 0.448 | 5.737 | 0 |  (0 transits with data) |
| 2.142267 d | 133.9 | 0.267 | 5.667 | 0 |  (0 transits with data) |
| 6.916727 d | 123.2 | 0.987 | 5.565 | 4 | candidate |
| 1.180877 d | 57.01 | 0.757 | 5.461 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

