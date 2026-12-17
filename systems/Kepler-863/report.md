# Kepler-863

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273500946 | 1 | 2 min | 18,408 | 2460507 to 2460533 |
| Kepler | kplr007629518 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-863 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 5.56) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | folded (SNR 36.9) | — | 0.02501 +0.00065 −0.00047 | 89.44 +0.39 −0.52 | 0.230 +0.186 −0.158 | 23.54 +0.62 −1.50 | 5.054 +0.056 −0.062 | 625 +33 −24 | ok, 84 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 94 transits folded at one period: T0 2455687.91796 ± 0.00429, P 15.5946378 ± 0.000159 d, 633 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-863 b folded, Kepler](figures/Kepler-863_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-863 b subtracted; 18,336 points over 26.5849 d, white noise 37960 ppm; periods 0.5 to 13.292 d; the periodogram's noise floor is SNR 2.75. Listed: 0.6165203 d (33750 ppm, SNR 24.06, 41 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6165203 d | 33750 | 1.93 | 24.06 | 41 | threshold |
| 1.233277 d | 32950 | 1.91 | 17.26 | 22 | alias (secondary eclipse at phase 0.505, 99% of the transit's depth (SNR 15.7): a companion that bright is a star (eclipsing binary)) |
| 1.84948 d | 35310 | 1.85 | 14.58 | 14 | alias (secondary eclipse at phase 0.660, 92% of the transit's depth (SNR 13.0): a companion that bright is a star (eclipsing binary)) |
| 2.466277 d | 33560 | 1.96 | 12.69 | 11 | alias (secondary eclipse at phase 0.501, 94% of the transit's depth (SNR 11.7): a companion that bright is a star (eclipsing binary)) |
| 3.083343 d | 37170 | 1.85 | 11.7 | 8 | alias (secondary eclipse at phase 0.802, 88% of the transit's depth (SNR 11.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-863 b subtracted; 64,575 points over 1459.45 d, white noise 437.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.58006 d | 132 | 1.79 | 5.632 | 125 | candidate |
| 12.904 d | 199.5 | 0.862 | 5.324 | 0 |  (0 transits with data) |
| 5.605508 d | 159.4 | 0.568 | 5.324 | 0 |  (0 transits with data) |
| 2.95508 d | 97.64 | 0.741 | 5.118 | 0 |  (0 transits with data) |
| 2.577792 d | 74.03 | 1.11 | 5.059 | 126 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

