# Kepler-781

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158489897 | 3 | 2 min | 45,241 | 2460480 to 2460559 |
| Kepler | kplr010330115 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-781 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.38) | — | — | — | — | — | — | — | not run |
| Kepler | 99 | folded (SNR 35) | — | 0.02968 +0.00091 −0.00088 | 89.31 +0.37 −0.29 | 0.354 +0.122 −0.182 | 29.22 +1.17 −1.45 | 3.339 +0.083 −0.088 | 881 +55 −51 | ok, 98 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 110 transits folded at one period: T0 2455700.36058 ± 0.0028, P 13.2140655 ± 0.0000877 d, 919 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** velocity search incomplete.

![Kepler-781 b folded, Kepler](figures/Kepler-781_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-781 b subtracted; 44,986 points over 79.318 d, white noise 38650 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.34592 d | 28920 | 1.57 | 6.479 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 10.16023 d | 21100 | 0.835 | 5.843 | 7 | candidate |
| 26.7491 d | 18230 | 3.03 | 5.701 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 14.24573 d | 18100 | 1.52 | 5.685 | 4 | unstable |
| 0.905871 d | 9249 | 0.368 | 5.467 | 70 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-781 b subtracted; 64,573 points over 1459.45 d, white noise 587.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.3877 d | 295.7 | 2.34 | 6.3 | 43 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 35, 9.6σ; another planet's transit or a gap's edge?)) |
| 2.497189 d | 141.6 | 0.749 | 6.01 | 0 |  (0 transits with data) |
| 10.431 d | 230 | 1.16 | 5.939 | 48 | candidate |
| 2.937441 d | 171.5 | 0.591 | 5.92 | 0 |  (0 transits with data) |
| 1.872666 d | 135.8 | 0.509 | 5.483 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

