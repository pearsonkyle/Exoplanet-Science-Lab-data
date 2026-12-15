# Kepler-1477

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123314844 | 3 | 2 min | 48,291 | 2460313 to 2460533 |
| Kepler | kplr007091432 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1477 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 114 | folded (SNR 13) | — | 0.01543 +0.00066 −0.00068 | 87.72 +0.18 −0.17 | 0.769 +0.031 −0.038 | 19.32 +0.82 −0.73 | 3.023 +0.154 −0.126 | 238 +21 −21 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455695.11521 ± 0.00255, P 11.5553389 ± 0.00007 d, 190 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1477 b folded, Kepler](figures/Kepler-1477_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1477 b subtracted; 47,985 points over 220.278 d, white noise 12700 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8077113 d | 1424 | 4.3 | 9.53 | 85 | threshold (secondary eclipse at phase 0.480, 79% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 1.211529 d | 1543 | 4.11 | 8.208 | 56 | alias |
| 1.615317 d | 1674 | 3.55 | 7.262 | 42 | alias |
| 2.019092 d | 1720 | 4.11 | 7.187 | 34 | candidate |
| 3.643491 d | 2756 | 1.99 | 5.995 | 17 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1477 b subtracted; 64,594 points over 1459.45 d, white noise 348.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9186109 d | 102.9 | 0.155 | 5.851 | 0 |  (0 transits with data) |
| 48.0488 d | 205.5 | 1.78 | 5.573 | 28 | candidate |
| 2.758559 d | 109 | 0.422 | 5.564 | 0 |  (0 transits with data) |
| 8.924118 d | 138.5 | 0.735 | 5.44 | 0 |  (0 transits with data) |
| 0.6544076 d | 68.54 | 0.214 | 5.381 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

