# Kepler-1920

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003745559 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1920 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 46 | folded (SNR 18.7) | — | 0.02982 +0.00780 −0.00350 | 88.70 +0.09 −0.11 | 0.962 +0.022 −0.016 | 42.55 +2.81 −2.69 | 1.996 +0.177 −0.168 | 889 +526 −197 | ok, 10 windows |

Kepler: too shallow to time transit by transit; all 49 transits folded at one period: T0 2455695.73572 ± 0.00172, P 30.2539874 ± 0.000124 d, 490 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1920 b folded, Kepler](figures/Kepler-1920_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1920 b subtracted; 64,564 points over 1459.45 d, white noise 247.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.67173 d | 184.9 | 7.63 | 7.191 | 15 | candidate (inconsistent depths: χ²/dof 4.4) |
| 79.73699 d | 179.8 | 7.89 | 7.013 | 15 | candidate (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 7.1) |
| 52.68902 d | 179.2 | 4.41 | 6.954 | 26 | alias (inconsistent depths: χ²/dof 6.8) |
| 43.18923 d | 94.43 | 12.5 | 6.637 | 31 | candidate (inconsistent depths: χ²/dof 5.8) |
| 30.60386 d | 99.69 | 7.17 | 6.308 | 43 | residue (inconsistent depths: χ²/dof 6.0) |

![Periodogram, Kepler](figures/residual_kepler.svg)

