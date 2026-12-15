# Kepler-1685

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008110767 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1685 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 57 | folded (SNR 16) | — | 0.02139 +0.00081 −0.00080 | 89.57 +0.28 −0.30 | 0.273 +0.170 −0.173 | 36.24 +1.57 −1.83 | 4.207 +0.159 −0.143 | 458 +35 −34 | ok, 57 windows |

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455797.03286 ± 0.00345, P 20.4905466 ± 0.000197 d, 471 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1685 b folded, Kepler](figures/Kepler-1685_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1685 b subtracted; 54,763 points over 1238.54 d, white noise 559.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.12565 d | 373.3 | 0.729 | 6.056 | 0 |  (0 transits with data) |
| 16.96162 d | 323.3 | 0.988 | 5.948 | 1 |  (1 transit with data) |
| 7.976082 d | 262.2 | 0.698 | 5.843 | 0 |  (0 transits with data) |
| 9.596775 d | 263.4 | 0.817 | 5.799 | 0 |  (0 transits with data) |
| 6.426435 d | 226 | 0.61 | 5.271 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

