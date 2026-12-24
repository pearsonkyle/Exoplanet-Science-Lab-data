# Kepler-1072

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63072565 | 10 | 30 min, 10 min, 2 min | 87,217 | 2458683 to 2460559 |
| Kepler | kplr009649706 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1072 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 160 | not recovered (fold SNR 4.49) | — | — | — | — | — | — | — | not run |
| Kepler | 860 | folded (SNR 42.3) | — | 0.01103 +0.00022 −0.00019 | 88.00 +1.35 −1.97 | 0.152 +0.144 −0.103 | 4.33 +0.11 −0.14 | 2.772 +0.059 −0.054 | 122 +5 −4 | ok, 847 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 914 transits folded at one period: T0 2455694.08734 ± 0.00242, P 1.5690626 ± 0.000009 d, 121 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 5330 m/s, mass < 32.78 M Jup (95%), e held.

![Kepler-1072 b folded, Kepler](figures/Kepler-1072_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1072 b subtracted; 86,763 points over 1875.84 d, white noise 10430 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.38432 d | 10240 | 4.31 | 6.737 | 3 | alias (single event: one transit carries 69% of the SNR²) |
| 51.18202 d | 5263 | 2.83 | 6.197 | 5 | candidate |
| 26.75309 d | 2497 | 4.34 | 5.214 | 10 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 26, 4.8σ; another planet's transit or a gap's edge?)) |
| 8.558045 d | 1734 | 2.51 | 4.966 | 33 | alias |
| 1.330257 d | 565.5 | 3.64 | 4.619 | 192 | candidate (one transit deviates (epoch 536, 5.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1072 b subtracted; 64,574 points over 1459.45 d, white noise 176.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.50404 d | 55.1 | 8.5 | 5.78 | 25 | candidate |
| 0.7431668 d | 36.84 | 0.242 | 5.56 | 0 |  (0 transits with data) |
| 3.885008 d | 32.37 | 1.53 | 5.401 | 336 | alias |
| 5.485501 d | 36.21 | 1.7 | 5.294 | 236 | candidate |
| 1.828504 d | 19.61 | 1.64 | 4.915 | 714 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)
