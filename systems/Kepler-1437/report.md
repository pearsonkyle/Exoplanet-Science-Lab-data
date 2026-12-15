# Kepler-1437

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26541175 | 2 | 2 min | 33,349 | 2460507 to 2460559 |
| Kepler | kplr011455181 | 16 | 29 min | 63,168 | 2455003 to 2456424 |

## Kepler-1437 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 122 | folded (SNR 8.54) | — | 0.01126 +0.00068 −0.00070 | 89.57 +0.30 −0.51 | 0.143 +0.172 −0.101 | 19.25 +1.81 −1.82 | 4.293 +0.496 −0.419 | 127 +16 −15 | ok, 122 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 130 transits folded at one period: T0 2455717.71173 ± 0.00685, P 10.9295157 ± 0.000183 d, 117 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1437 b folded, Kepler](figures/Kepler-1437_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1437 b subtracted; 33,187 points over 52.654 d, white noise 33810 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.044916 d | 27150 | 0.555 | 5.715 | 4 | candidate (single event: one transit carries 57% of the SNR²) |
| 0.5305335 d | 10070 | 0.171 | 5.516 | 87 | candidate |
| 9.542411 d | 18260 | 0.892 | 5.428 | 5 | candidate |
| 2.225141 d | 14730 | 0.301 | 5.334 | 22 | candidate |
| 2.161297 d | 14840 | 0.266 | 5.065 | 22 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1437 b subtracted; 62,962 points over 1421.2 d, white noise 451 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.773982 d | 141.1 | 0.652 | 5.874 | 0 |  (0 transits with data) |
| 8.34973 d | 159.2 | 1 | 5.54 | 5 | candidate |
| 1.697823 d | 101 | 0.476 | 5.355 | 0 |  (0 transits with data) |
| 6.559811 d | 136.5 | 0.924 | 5.158 | 0 |  (0 transits with data) |
| 1.890981 d | 67.98 | 1.04 | 5.061 | 76 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

