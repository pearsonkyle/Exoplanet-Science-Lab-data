# Kepler-1892

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268492383 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr006636320 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1892 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |
| Kepler | 214 | folded (SNR 13.4) | — | 0.01548 +0.00074 −0.00067 | 89.01 +0.68 −0.81 | 0.301 +0.204 −0.200 | 17.38 +1.23 −1.45 | 2.651 +0.155 −0.102 | 240 +23 −20 | ok, 206 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 229 transits folded at one period: T0 2455691.90686 ± 0.00233, P 6.3312860 ± 0.0000351 d, 228 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1892 b folded, Kepler](figures/Kepler-1892_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1892 b subtracted; 36,398 points over 52.6541 d, white noise 56190 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5015526 d | 8335 | 0.898 | 6.853 | 99 | alias |
| 0.7524532 d | 10620 | 0.732 | 6.496 | 67 | alias |
| 0.8776869 d | 14060 | 0.412 | 5.935 | 57 | candidate |
| 1.505612 d | 17370 | 0.455 | 5.875 | 33 | candidate |
| 1.003077 d | 8636 | 1.15 | 5.838 | 52 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1892 b subtracted; 64,570 points over 1459.45 d, white noise 511.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.66116 d | 309.8 | 0.678 | 6.005 | 0 |  (0 transits with data) |
| 0.8632538 d | 120.1 | 0.224 | 5.535 | 0 |  (0 transits with data) |
| 12.65926 d | 197.2 | 1.23 | 5.466 | 53 | residue |
| 3.120632 d | 150.5 | 0.49 | 5.297 | 0 |  (0 transits with data) |
| 1.411151 d | 100.6 | 0.481 | 5.268 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

