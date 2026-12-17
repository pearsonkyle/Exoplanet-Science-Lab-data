# Kepler-761

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159442087 | 2 | 2 min | 34,980 | 2460507 to 2460559 |
| Kepler | kplr008229696 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-761 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.62) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | folded (SNR 32.5) | — | 0.01916 +0.00041 −0.00045 | 89.32 +0.44 −0.37 | 0.262 +0.122 −0.167 | 21.77 +0.65 −0.90 | 3.500 +0.049 −0.056 | 367 +16 −17 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 143 transits folded at one period: T0 2455691.20758 ± 0.00292, P 10.1280717 ± 0.0000702 d, 382 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-761 b folded, Kepler](figures/Kepler-761_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-761 b subtracted; 34,812 points over 52.6509 d, white noise 15850 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.539199 d | 5203 | 1.03 | 5.486 | 12 | candidate |
| 8.594237 d | 8673 | 0.758 | 5.482 | 6 | candidate |
| 2.832824 d | 4272 | 1.02 | 5.47 | 18 | candidate |
| 2.271043 d | 2473 | 2.44 | 5.403 | 22 | alias |
| 15.99673 d | 5626 | 3.41 | 5.402 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-761 b subtracted; 64,555 points over 1459.45 d, white noise 302.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.66092 d | 193.2 | 1.55 | 6.017 | 35 | candidate |
| 67.63828 d | 199.9 | 1.9 | 5.375 | 22 | candidate |
| 7.62441 d | 93.18 | 1 | 5.158 | 11 | alias |
| 5.17346 d | 84.8 | 0.809 | 5.082 | 0 |  (0 transits with data) |
| 3.290921 d | 54.42 | 1.28 | 5.065 | 230 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

