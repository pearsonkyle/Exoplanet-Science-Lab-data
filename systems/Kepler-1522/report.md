# Kepler-1522

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267673944 | 8 | 2 min | 122,581 | 2460286 to 2460584 |
| Kepler | kplr012784167 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1522 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 95 | not recovered (fold SNR 2.54) | — | — | — | — | — | — | — | not run |
| Kepler | 720 | folded (SNR 47.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 780 transits folded at one period: T0 2455695.11622 ± 0.00168, P 1.8478844 ± 0.00000739 d, 270 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1522 b subtracted; 121,810 points over 298.536 d, white noise 25160 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.99556 d | 15390 | 9.38 | 9.132 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 86.09992 d | 14340 | 10.1 | 8.633 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 60.76159 d | 11570 | 6.74 | 8.499 | 4 | candidate (one transit deviates (epoch 1, 2.9σ; another planet's transit or a gap's edge?)) |
| 30.38473 d | 12430 | 5.34 | 7.788 | 4 | threshold |
| 27.52884 d | 5827 | 7.49 | 7.211 | 7 | candidate (one transit deviates (epoch 1, 3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1522 b subtracted; 64,572 points over 1459.45 d, white noise 268.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.538282 d | 50.21 | 0.537 | 5.129 | 0 |  (0 transits with data) |
| 1.40916 d | 48.64 | 0.481 | 4.901 | 0 |  (0 transits with data) |
| 0.7691358 d | 35.18 | 0.497 | 4.898 | 0 |  (0 transits with data) |
| 0.5510192 d | 39.41 | 0.272 | 4.819 | 0 |  (0 transits with data) |
| 1.056961 d | 39.44 | 0.496 | 4.68 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

