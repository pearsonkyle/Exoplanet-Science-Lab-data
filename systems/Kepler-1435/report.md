# Kepler-1435

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159647919 | 8 | 30 min, 10 min, 2 min, 3 min | 76,083 | 2458711 to 2460559 |
| Kepler | kplr008751796 | 18 | 29 min | 65,267 | 2454954 to 2456424 |

## Kepler-1435 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 302 | folded (SNR 14.3) | — | 0.00608 +0.00024 −0.00022 | 88.75 +0.82 −1.10 | 0.198 +0.165 −0.130 | 8.99 +0.28 −0.29 | 3.721 +0.111 −0.192 | 37 +3 −3 | ok, 301 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 327 transits folded at one period: T0 2455687.54386 ± 0.00311, P 4.4533891 ± 0.0000327 d, 37.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1435 b folded, Kepler](figures/Kepler-1435_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1435 b subtracted; 75,653 points over 1847.82 d, white noise 2994 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.58233 d | 6044 | 2.01 | 9.161 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 76.8425 d | 7558 | 1.1 | 8.665 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 57.63188 d | 7558 | 1.1 | 8.665 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 71.97814 d | 5590 | 1.86 | 8.177 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 88.58848 d | 5581 | 1.86 | 8.161 | 2 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1435 b subtracted; 65,049 points over 1470.42 d, white noise 103.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.2448 d | 65.11 | 4 | 6.568 | 19 | candidate |
| 2.706942 d | 21.01 | 0.855 | 5.102 | 0 |  (0 transits with data) |
| 2.159543 d | 6.15 | 7.4 | 5.037 | 631 | alias |
| 2.789989 d | 9.755 | 3.75 | 4.858 | 489 | candidate (one transit deviates (epoch 366, 6.7σ; another planet's transit or a gap's edge?)) |
| 0.9470429 d | 10.39 | 1.04 | 4.696 | 178 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

