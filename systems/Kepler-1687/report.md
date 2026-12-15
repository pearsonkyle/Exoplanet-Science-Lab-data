# Kepler-1687

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416281238 | 4 | 2 min | 63,750 | 2460480 to 2460584 |
| Kepler | kplr012156347 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1687 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.08) | — | — | — | — | — | — | — | not run |
| Kepler | 233 | folded (SNR 16.3) | — | 0.01761 +0.00073 −0.00071 | 88.63 +0.62 −0.43 | 0.424 +0.113 −0.186 | 17.73 +0.85 −0.92 | 2.312 +0.098 −0.105 | 310 +26 −25 | ok, 216 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 250 transits folded at one period: T0 2455691.97492 ± 0.00193, P 5.7795713 ± 0.0000264 d, 307 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1687 b folded, Kepler](figures/Kepler-1687_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1687 b subtracted; 63,397 points over 104.447 d, white noise 24520 ppm; periods 0.5 to 52.223 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.384332 d | 6541 | 0.324 | 5.997 | 66 | candidate |
| 0.9231585 d | 5191 | 0.342 | 5.901 | 96 | candidate |
| 0.5154184 d | 3675 | 0.336 | 5.556 | 173 | candidate |
| 2.067814 d | 6197 | 0.474 | 5.491 | 42 | candidate |
| 0.5956201 d | 3371 | 0.43 | 5.364 | 150 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1687 b subtracted; 64,581 points over 1459.45 d, white noise 532.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.885 d | 272.3 | 3.39 | 7.871 | 45 | threshold |
| 57.77036 d | 280.5 | 3.77 | 6.134 | 23 | alias |
| 2.003431 d | 140 | 0.484 | 5.936 | 0 |  (0 transits with data) |
| 5.28289 d | 170 | 0.784 | 5.671 | 0 |  (0 transits with data) |
| 0.6203949 d | 71.9 | 0.476 | 5.419 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

