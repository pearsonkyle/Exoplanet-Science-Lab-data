# Kepler-1014

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164883912 | 5 | 2 min | 82,667 | 2460313 to 2460559 |
| Kepler | kplr008218379 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1014 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 79 | folded (SNR 38.6) | — | 0.02509 +0.00062 −0.00062 | 88.61 +0.19 −0.19 | 0.745 +0.041 −0.055 | 30.61 +2.50 −2.08 | 2.907 +0.057 −0.049 | 629 +31 −31 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455696.03269 ± 0.0025, P 16.5710369 ± 0.0000985 d, 545 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1014 b folded, Kepler](figures/Kepler-1014_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1014 b subtracted; 82,230 points over 246.344 d, white noise 14580 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.40766 d | 10170 | 0.354 | 6.251 | 9 | alias |
| 31.14522 d | 3593 | 4.88 | 6.023 | 5 | alias (single event: one transit carries 63% of the SNR²) |
| 15.53826 d | 4024 | 2.65 | 5.917 | 7 | unstable |
| 27.14126 d | 5341 | 2.6 | 5.882 | 4 | candidate (single event: one transit carries 59% of the SNR²) |
| 17.70127 d | 7104 | 0.881 | 5.838 | 6 | unstable (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1014 b subtracted; 64,578 points over 1459.45 d, white noise 247.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.13832 d | 75.06 | 3.44 | 7.685 | 131 | threshold |
| 57.10265 d | 205.8 | 2.37 | 7.086 | 23 | candidate |
| 2.725247 d | 95.8 | 0.359 | 6.14 | 0 |  (0 transits with data) |
| 5.325822 d | 69.88 | 1.26 | 5.952 | 138 | candidate |
| 9.833004 d | 50.68 | 4.02 | 5.836 | 137 | candidate (one transit deviates (epoch 50, 5.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

