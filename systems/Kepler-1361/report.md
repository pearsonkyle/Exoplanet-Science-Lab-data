# Kepler-1361

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164525875 | 10 | 30 min, 10 min, 2 min | 85,928 | 2458683 to 2460559 |
| Kepler | kplr009995402 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1361 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 71 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| Kepler | 379 | folded (SNR 13.9) | — | 0.00878 +0.00029 −0.00028 | 89.44 +0.40 −0.57 | 0.112 +0.113 −0.081 | 11.50 +0.32 −0.28 | 2.376 +0.052 −0.074 | 77 +5 −5 | ok, 344 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 403 transits folded at one period: T0 2455695.26456 ± 0.00219, P 3.5755025 ± 0.0000186 d, 68.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1361 b folded, Kepler](figures/Kepler-1361_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1361 b subtracted; 85,468 points over 1875.84 d, white noise 5728 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.11742 d | 509400 | 0.289 | 92.11 | 0 | residue (0 transits with data) |
| 98.06541 d | 243000 | 0.262 | 64.4 | 0 | residue (0 transits with data) |
| 68.76475 d | 242800 | 0.262 | 63.96 | 0 | residue (0 transits with data) |
| 64.9906 d | 236000 | 0.262 | 62.74 | 0 | residue (0 transits with data) |
| 58.36996 d | 176700 | 0.262 | 54.14 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1361 b subtracted; 64,543 points over 1459.45 d, white noise 178.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.05494 d | 134.3 | 3.26 | 6.914 | 17 | candidate |
| 41.11729 d | 82.54 | 4.14 | 6.494 | 30 | residue (inconsistent depths: χ²/dof 2.3) |
| 2.307658 d | 28.91 | 1.35 | 5.213 | 415 | candidate |
| 0.6819521 d | 32.13 | 0.313 | 5.155 | 0 |  (0 transits with data) |
| 1.691682 d | 33.57 | 0.661 | 5.037 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

