# Kepler-1960

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271253848 | 2 | 2 min | 34,439 | 2460507 to 2460559 |
| Kepler | kplr009898017 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1960 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.74) | — | — | — | — | — | — | — | not run |
| Kepler | 580 | folded (SNR 9.28) | — | 0.00817 +0.00039 −0.00041 | 88.02 +1.39 −1.71 | 0.204 +0.172 −0.143 | 5.92 +0.40 −0.33 | 2.895 +0.196 −0.198 | 67 +7 −7 | ok, 569 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 626 transits folded at one period: T0 2455695.24578 ± 0.00295, P 2.2979512 ± 0.0000161 d, 63.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1960 b folded, Kepler](figures/Kepler-1960_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1960 b subtracted; 34,245 points over 52.654 d, white noise 25910 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.971342 d | 8155 | 0.736 | 5.146 | 18 | candidate |
| 1.016279 d | 6712 | 0.404 | 5.019 | 46 | candidate |
| 2.52871 d | 10250 | 0.361 | 4.778 | 20 | candidate |
| 1.719052 d | 8526 | 0.363 | 4.736 | 28 | alias |
| 6.074882 d | 7219 | 2.21 | 4.634 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1960 b subtracted; 64,585 points over 1459.45 d, white noise 334 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.649958 d | 107.1 | 0.721 | 5.785 | 0 |  (0 transits with data) |
| 2.041971 d | 114.5 | 0.248 | 5.403 | 0 |  (0 transits with data) |
| 1.495502 d | 64.07 | 0.528 | 5.196 | 0 |  (0 transits with data) |
| 0.8755891 d | 51.14 | 0.475 | 5.151 | 0 |  (0 transits with data) |
| 4.582065 d | 65.92 | 1.4 | 4.961 | 238 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

