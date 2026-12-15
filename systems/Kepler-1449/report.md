# Kepler-1449

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298962633 | 3 | 2 min | 46,350 | 2460480 to 2460559 |
| Kepler | kplr012056139 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1449 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 105 | folded (SNR 10.7) | — | 0.01281 +0.00062 −0.00069 | 87.95 +0.73 −0.47 | 0.520 +0.089 −0.162 | 14.59 +0.98 −0.83 | 6.009 +0.331 −0.209 | 164 +16 −17 | ok, 104 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 110 transits folded at one period: T0 2455698.22882 ± 0.00595, P 13.2274393 ± 0.000187 d, 146 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1449 b folded, Kepler](figures/Kepler-1449_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1449 b subtracted; 46,085 points over 79.3181 d, white noise 28720 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.655116 d | 3082 | 1.14 | 5.505 | 99 | candidate |
| 16.79108 d | 11800 | 2.3 | 5.356 | 3 | candidate |
| 1.53132 d | 7042 | 0.478 | 5.315 | 42 | candidate |
| 10.31169 d | 9796 | 1.43 | 5.187 | 7 | candidate |
| 3.277054 d | 5667 | 1.42 | 5.049 | 20 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1449 b subtracted; 64,582 points over 1459.45 d, white noise 439.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.754276 d | 83.5 | 0.639 | 5.456 | 0 |  (0 transits with data) |
| 11.13847 d | 147.6 | 1.18 | 5.112 | 46 | alias |
| 1.067808 d | 70.73 | 0.463 | 5.035 | 0 |  (0 transits with data) |
| 4.387442 d | 82.56 | 1.37 | 4.955 | 236 | alias |
| 1.664218 d | 77.19 | 0.571 | 4.868 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

