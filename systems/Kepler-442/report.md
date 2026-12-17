# Kepler-442

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004138008 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-442 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 12 | folded (SNR 8.49) | — | 0.01844 +0.00134 −0.00124 | 89.77 +0.06 −0.06 | 0.546 +0.128 −0.138 | 134.64 +4.77 −4.95 | 5.468 +0.452 −0.536 | 340 +51 −44 | ok, 11 windows |

Kepler: too shallow to time transit by transit; all 13 transits folded at one period: T0 2455737.26384 ± 0.0053, P 112.3062251 ± 0.00141 d, 353 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-442 b folded, Kepler](figures/Kepler-442_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-442 b subtracted; 64,545 points over 1459.45 d, white noise 368.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.3058 d | 271 | 0.677 | 6.018 | 0 |  (0 transits with data) |
| 22.16574 d | 294.6 | 0.59 | 5.827 | 0 |  (0 transits with data) |
| 2.662229 d | 146.3 | 0.264 | 5.672 | 0 |  (0 transits with data) |
| 9.429797 d | 162.3 | 0.735 | 5.657 | 0 |  (0 transits with data) |
| 6.78352 d | 144.5 | 0.658 | 5.618 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

