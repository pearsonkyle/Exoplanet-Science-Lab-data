# Kepler-751

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271259677 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr008174625 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-751 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.26) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | folded (SNR 42.1) | — | 0.02443 +0.00049 −0.00043 | 89.59 +0.27 −0.27 | 0.228 +0.135 −0.148 | 31.76 +0.78 −1.19 | 4.181 +0.051 −0.046 | 597 +24 −21 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 84 transits folded at one period: T0 2455689.91980 ± 0.00356, P 17.4448988 ± 0.000147 d, 641 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-751 b folded, Kepler](figures/Kepler-751_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-751 b subtracted; 36,398 points over 52.6539 d, white noise 25260 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5161361 d | 3917 | 5.24 | 7.487 | 102 | candidate |
| 0.9724452 d | 5499 | 4.8 | 7.051 | 53 | alias |
| 1.459301 d | 5291 | 4.99 | 5.832 | 36 | alias |
| 1.031251 d | 3712 | 5.93 | 5.797 | 51 | alias |
| 2.432043 d | 6519 | 4.88 | 5.397 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-751 b subtracted; 64,570 points over 1459.45 d, white noise 331.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.48487 d | 119.7 | 3.66 | 5.762 | 44 | candidate |
| 1.973779 d | 80.99 | 0.502 | 5.643 | 0 |  (0 transits with data) |
| 6.746584 d | 101.3 | 1.09 | 5.626 | 44 | candidate |
| 14.37538 d | 160.6 | 0.897 | 5.605 | 0 |  (0 transits with data) |
| 4.975225 d | 99.06 | 0.805 | 5.573 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

