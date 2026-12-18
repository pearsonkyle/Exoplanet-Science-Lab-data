# Kepler-1302

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417678115 | 3 | 2 min | 46,349 | 2460480 to 2460559 |
| Kepler | kplr011962284 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1302 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 148 | folded (SNR 12.8) | — | 0.01835 +0.00104 −0.00106 | 87.98 +0.14 −0.14 | 0.839 +0.030 −0.035 | 23.82 +0.92 −0.90 | 1.638 +0.118 −0.107 | 337 +39 −38 | ok, 147 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 164 transits folded at one period: T0 2455693.36100 ± 0.00138, P 8.8392744 ± 0.000029 d, 251 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1302 b folded, Kepler](figures/Kepler-1302_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1302 b subtracted; 46,088 points over 79.3183 d, white noise 15300 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.991357 d | 4513 | 0.493 | 5.351 | 33 | candidate |
| 8.174768 d | 5171 | 1.47 | 5.323 | 8 | candidate |
| 19.25939 d | 4411 | 3.59 | 5.146 | 4 | candidate |
| 5.305458 d | 5759 | 0.682 | 5.047 | 13 | candidate |
| 5.643322 d | 4832 | 1.1 | 4.936 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1302 b subtracted; 64,573 points over 1459.45 d, white noise 371 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.66886 d | 183.2 | 2.41 | 5.527 | 32 | candidate |
| 0.5674315 d | 82.25 | 0.16 | 5.338 | 0 |  (0 transits with data) |
| 3.91024 d | 101 | 0.729 | 5.32 | 0 |  (0 transits with data) |
| 5.409882 d | 122 | 0.687 | 5.287 | 0 |  (0 transits with data) |
| 6.374454 d | 110.9 | 0.968 | 5.234 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

