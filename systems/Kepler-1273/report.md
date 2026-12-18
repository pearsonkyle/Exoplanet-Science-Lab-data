# Kepler-1273

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279913214 | 2 | 2 min | 34,749 | 2460507 to 2460559 |
| Kepler | kplr008676148 | 16 | 29 min | 63,168 | 2455003 to 2456424 |

## Kepler-1273 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| Kepler | 47 | folded (SNR 13.9) | — | 0.02157 +0.00085 −0.00084 | 89.71 +0.19 −0.20 | 0.249 +0.160 −0.167 | 49.07 +2.03 −2.07 | 4.376 +0.153 −0.175 | 465 +37 −36 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455706.75186 ± 0.0037, P 28.6252026 ± 0.000258 d, 455 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1273 b folded, Kepler](figures/Kepler-1273_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1273 b subtracted; 34,579 points over 52.6507 d, white noise 43010 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 2.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.389781 d | 18960 | 0.539 | 5.162 | 15 | candidate |
| 15.66982 d | 26610 | 1.2 | 5.09 | 3 | candidate |
| 8.092549 d | 22490 | 0.775 | 4.964 | 7 | candidate |
| 2.20173 d | 14930 | 0.597 | 4.955 | 21 | candidate |
| 0.5202783 d | 2494 | 4.32 | 4.847 | 93 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1273 b subtracted; 62,962 points over 1421.2 d, white noise 550.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.79828 d | 601.8 | 1.89 | 7.022 | 15 | candidate |
| 65.15722 d | 240.4 | 6.7 | 6.091 | 20 | candidate (inconsistent depths: χ²/dof 3.6) |
| 26.32958 d | 347.2 | 1.25 | 6.054 | 26 | unstable |
| 14.95412 d | 217.6 | 1.64 | 5.713 | 86 | candidate |
| 24.4185 d | 271.6 | 1.71 | 5.696 | 54 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

