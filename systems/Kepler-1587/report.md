# Kepler-1587

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26656768 | 4 | 2 min | 67,539 | 2460313 to 2460559 |
| Kepler | kplr011612280 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1587 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 6.04) | — | — | — | — | — | — | — | not run |
| Kepler | 142 | folded (SNR 9.81) | — | 0.00788 +0.00037 −0.00039 | 88.93 +0.72 −0.70 | 0.262 +0.156 −0.178 | 13.75 +0.61 −0.58 | 5.001 +0.290 −0.197 | 62 +6 −6 | ok, 140 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 154 transits folded at one period: T0 2455694.98316 ± 0.00529, P 9.4060714 ± 0.000118 d, 55.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1587 b folded, Kepler](figures/Kepler-1587_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1587 b subtracted; 67,157 points over 246.34 d, white noise 12010 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7874901 d | 1773 | 4.36 | 9.162 | 121 | threshold (secondary eclipse at phase 0.499, 82% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 1.181277 d | 2123 | 4.17 | 8.59 | 81 | threshold |
| 1.575121 d | 1829 | 4.56 | 6.992 | 61 | alias |
| 3.543729 d | 2304 | 5.07 | 6.881 | 29 | alias |
| 2.36246 d | 2224 | 4.43 | 6.871 | 41 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1587 b subtracted; 64,546 points over 1459.45 d, white noise 187.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8811927 d | 40.37 | 0.314 | 5.777 | 0 |  (0 transits with data) |
| 3.099541 d | 39.15 | 1.02 | 5.472 | 35 | candidate |
| 7.190088 d | 54.23 | 1.23 | 5.427 | 94 | candidate |
| 4.116893 d | 42.67 | 1.02 | 5.211 | 30 | candidate |
| 1.650165 d | 36.68 | 0.546 | 5.147 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

