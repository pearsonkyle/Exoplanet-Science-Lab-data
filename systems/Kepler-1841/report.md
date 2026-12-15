# Kepler-1841

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121329580 | 4 | 2 min | 69,853 | 2460313 to 2460533 |
| Kepler | kplr005436013 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1841 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 12.5) | — | 0.01335 +0.00059 −0.00069 | 89.20 +0.15 −0.13 | 0.565 +0.071 −0.095 | 40.24 +1.72 −1.61 | 4.131 +0.214 −0.210 | 178 +16 −18 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 56 transits folded at one period: T0 2455688.96737 ± 0.00348, P 25.8858795 ± 0.000214 d, 165 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1841 b folded, Kepler](figures/Kepler-1841_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1841 b subtracted; 69,437 points over 220.275 d, white noise 16420 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 4.26. Listed: 0.8365249 d (1183 ppm, SNR 9.215, 121 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8365249 d | 1183 | 6.15 | 9.215 | 121 | candidate |
| 1.673077 d | 1509 | 4.85 | 7.188 | 59 | alias |
| 6.693168 d | 2324 | 5.95 | 6.595 | 16 | candidate |
| 20.23492 d | 8980 | 1.4 | 6.544 | 5 | candidate |
| 2.509224 d | 1832 | 3.59 | 6.369 | 41 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1841 b subtracted; 64,560 points over 1459.41 d, white noise 239.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7309555 d | 53.67 | 0.256 | 6.091 | 0 |  (0 transits with data) |
| 62.07604 d | 175.9 | 2.12 | 5.99 | 21 | candidate |
| 10.87821 d | 99.99 | 1.05 | 5.924 | 16 | candidate |
| 11.89179 d | 100.3 | 1.08 | 5.86 | 12 | alias |
| 24.16574 d | 80.95 | 2.97 | 5.396 | 53 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

