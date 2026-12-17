# Kepler-1966

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137627194 | 3 | 2 min | 54,988 | 2460340 to 2460559 |
| Kepler | kplr005962262 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1966 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.09) | — | — | — | — | — | — | — | not run |
| Kepler | 152 | folded (SNR 10.3) | — | 0.01113 +0.00069 −0.00066 | 88.45 +0.54 −0.36 | 0.534 +0.104 −0.172 | 19.80 +1.18 −1.10 | 2.877 +0.161 −0.221 | 124 +16 −14 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 169 transits folded at one period: T0 2455690.36938 ± 0.00258, P 8.6175210 ± 0.0000528 d, 119 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1966 b folded, Kepler](figures/Kepler-1966_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1966 b subtracted; 54,736 points over 219.427 d, white noise 20930 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5327951 d | 2328 | 2.67 | 9.724 | 144 | threshold |
| 0.7980036 d | 2095 | 3.6 | 8.715 | 98 | threshold |
| 1.06273 d | 2294 | 3.01 | 7.207 | 72 | alias |
| 1.864713 d | 2467 | 3.67 | 6.813 | 43 | candidate |
| 1.59894 d | 2350 | 3.49 | 6.765 | 48 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1966 b subtracted; 64,555 points over 1459.45 d, white noise 289.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.18344 d | 83.91 | 2.74 | 6.535 | 111 | candidate |
| 2.877061 d | 42.93 | 2.16 | 6.056 | 462 | alias |
| 24.36615 d | 104.8 | 2.81 | 5.917 | 57 | alias |
| 4.460468 d | 47.7 | 2.32 | 5.568 | 295 | candidate |
| 4.946241 d | 92.26 | 0.638 | 5.418 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

