# Kepler-1615

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158217620 | 4 | 2 min | 67,284 | 2460313 to 2460533 |
| Kepler | kplr006761777 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1615 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 30 | folded (SNR 7.74) | — | 0.01013 +0.00068 −0.00075 | 89.03 +0.22 −0.18 | 0.596 +0.085 −0.118 | 35.05 +1.95 −1.71 | 8.434 +0.568 −0.635 | 103 +14 −15 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 31 transits folded at one period: T0 2455688.98879 ± 0.0116, P 47.3121728 ± 0.0013 d, 90.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1615 b folded, Kepler](figures/Kepler-1615_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1615 b subtracted; 66,816 points over 220.275 d, white noise 15300 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.16662 d | 12090 | 1.27 | 6.86 | 3 | alias |
| 29.61439 d | 14220 | 0.992 | 6.314 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 23.07323 d | 7720 | 1.34 | 6.298 | 5 | candidate |
| 63.89949 d | 10930 | 1.66 | 6.222 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 43.70538 d | 13320 | 1.08 | 6.17 | 2 | unstable (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1615 b subtracted; 64,551 points over 1459.45 d, white noise 235.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.43574 d | 156.1 | 1.97 | 6.291 | 30 | unstable |
| 28.31488 d | 164.5 | 1.1 | 6.242 | 10 | candidate |
| 85.00786 d | 245.9 | 1.33 | 6.201 | 13 | candidate |
| 17.2062 d | 111.9 | 1.43 | 6.176 | 67 | candidate |
| 34.02877 d | 159.9 | 1.3 | 5.968 | 22 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

