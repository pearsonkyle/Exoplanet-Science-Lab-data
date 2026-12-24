# Kepler-1276

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121333541 | 9 | 30 min, 10 min, 2 min | 85,991 | 2458683 to 2460533 |
| Kepler | kplr005350244 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1276 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 107 | folded (SNR 16.4) | — | 0.00832 +0.00025 −0.00026 | 89.54 +0.32 −0.40 | 0.165 +0.143 −0.114 | 20.75 +0.68 −0.62 | 4.571 +0.134 −0.151 | 69 +4 −4 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 117 transits folded at one period: T0 2455692.69194 ± 0.00389, P 12.5722979 ± 0.000115 d, 69.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 5712 m/s, mass < 73.62 M Jup (95%), e held.

![Kepler-1276 b folded, Kepler](figures/Kepler-1276_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1276 b subtracted; 85,499 points over 1849.77 d, white noise 3702 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.62. Listed: 1.704336 d (1028 ppm, SNR 13.18, 134 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.704336 d | 1028 | 1.82 | 13.18 | 134 | threshold (odd/even transits offset by -27.2 min (4.9σ): an eccentric eclipsing binary at 3.4087 d?) |
| 3.408683 d | 1246 | 1.87 | 11.4 | 66 | alias (secondary eclipse at phase 0.506, 72% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |
| 0.5681094 d | 570.7 | 1.1 | 10.05 | 360 | alias |
| 0.8521656 d | 556.8 | 1.58 | 9.463 | 267 | alias (odd/even depths differ by 8.9σ; odd/even depths differ by 9.1σ (1103 and 32 ppm): an eclipsing binary at 1.7043 d?) |
| 6.817287 d | 1447 | 1.72 | 8.951 | 33 | alias (secondary eclipse at phase 0.754, 85% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1276 b subtracted; 65,035 points over 1470.42 d, white noise 95.74 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.923618 d | 10.52 | 7.62 | 6.781 | 470 | candidate |
| 5.845823 d | 9.996 | 13.5 | 6.079 | 241 | alias (one transit deviates (epoch 190, 7.7σ; another planet's transit or a gap's edge?)) |
| 5.992563 d | 34.39 | 0.88 | 5.847 | 0 |  (0 transits with data) |
| 8.737156 d | 22.38 | 3.58 | 5.787 | 156 | candidate |
| 2.946719 d | 11.06 | 4.76 | 5.608 | 462 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
