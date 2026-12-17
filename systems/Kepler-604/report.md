# Kepler-604

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63212809 | 6 | 2 min | 111,021 | 2459391 to 2460559 |
| Kepler | kplr007119481 | 11 | 29 min | 44,441 | 2455003 to 2456391 |

## Kepler-604 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 6.61) | — | — | — | — | — | — | — | not run |
| Kepler | 35 | folded (SNR 26.5) | — | 0.02415 +0.00056 −0.00055 | 88.72 +0.12 −0.10 | 0.759 +0.026 −0.035 | 34.04 +1.89 −1.42 | 3.986 +0.071 −0.071 | 583 +27 −26 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 41 transits folded at one period: T0 2455697.80617 ± 0.00341, P 25.8550305 ± 0.00022 d, 499 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-604 b folded, Kepler](figures/Kepler-604_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-604 b subtracted; 110,663 points over 1168.55 d, white noise 22970 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6024459 d | 8480 | 2.79 | 26.31 | 259 | threshold (inconsistent depths: χ²/dof 4.3; secondary eclipse at phase 0.482, 93% of the transit's depth (SNR 24.4): a companion that bright is a star (eclipsing binary)) |
| 0.9036424 d | 8356 | 2.92 | 21.71 | 173 | threshold (inconsistent depths: χ²/dof 3.9; secondary eclipse at phase 0.336, 97% of the transit's depth (SNR 21.0): a companion that bright is a star (eclipsing binary)) |
| 1.204895 d | 8645 | 2.87 | 19.24 | 129 | alias (inconsistent depths: χ²/dof 4.3; secondary eclipse at phase 0.513, 91% of the transit's depth (SNR 17.6): a companion that bright is a star (eclipsing binary)) |
| 1.508275 d | 8792 | 3.03 | 18.09 | 102 | threshold (inconsistent depths: χ²/dof 4.4; secondary eclipse at phase 0.600, 81% of the transit's depth (SNR 14.9): a companion that bright is a star (eclipsing binary)) |
| 1.806232 d | 8253 | 3.29 | 16.45 | 87 | alias (inconsistent depths: χ²/dof 4.4; secondary eclipse at phase 0.670, 85% of the transit's depth (SNR 14.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-604 b subtracted; 44,294 points over 1388.15 d, white noise 275.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.15748 d | 92.39 | 3.84 | 6.721 | 67 | candidate |
| 42.06711 d | 110.1 | 6.46 | 6.195 | 24 | candidate |
| 2.513942 d | 78.22 | 0.633 | 5.381 | 0 |  (0 transits with data) |
| 63.83312 d | 210.2 | 2.19 | 5.002 | 12 | candidate |
| 15.04185 d | 123.8 | 1.24 | 4.924 | 28 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

