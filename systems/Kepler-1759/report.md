# Kepler-1759

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267989857 | 4 | 2 min | 72,438 | 2460313 to 2460584 |
| Kepler | kplr011046025 | 14 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-1759 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 2.56) | — | — | — | — | — | — | — | not run |
| Kepler | 288 | folded (SNR 14.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 311 transits folded at one period: T0 2455695.57785 ± 0.00151, P 3.7202082 ± 0.0000134 d, 135 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1759 b subtracted; 72,079 points over 271.472 d, white noise 11470 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.666776 d | 3021 | 0.468 | 5.873 | 40 | candidate |
| 22.59528 d | 4219 | 2.24 | 5.526 | 4 | candidate |
| 32.65906 d | 5427 | 1.17 | 5.348 | 4 | candidate (single event: one transit carries 50% of the SNR²) |
| 2.472055 d | 2081 | 0.715 | 5.045 | 40 | alias |
| 18.49432 d | 5512 | 0.893 | 4.722 | 4 | candidate (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1759 b subtracted; 51,556 points over 1459.45 d, white noise 248.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.29681 d | 144.1 | 5.58 | 5.857 | 13 | candidate (one transit deviates (epoch 12, 3.4σ; another planet's transit or a gap's edge?)) |
| 4.036794 d | 33.88 | 3.39 | 4.941 | 260 | candidate |
| 27.7765 d | 105.2 | 2.41 | 4.938 | 40 | candidate |
| 20.12658 d | 136.5 | 0.994 | 4.852 | 0 |  (0 transits with data) |
| 32.02815 d | 117.6 | 1.82 | 4.383 | 32 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

