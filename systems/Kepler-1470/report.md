# Kepler-1470

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121733900 | 2 | 2 min | 34,206 | 2460480 to 2460533 |
| Kepler | kplr004736644 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1470 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.03) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | folded (SNR 9.34) | — | 0.01184 +0.00077 −0.00063 | 89.37 +0.38 −0.35 | 0.355 +0.178 −0.213 | 31.80 +1.18 −1.15 | 3.691 +0.206 −0.303 | 140 +19 −15 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 89 transits folded at one period: T0 2455694.79001 ± 0.00339, P 16.2946980 ± 0.000131 d, 151 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1470 b folded, Kepler](figures/Kepler-1470_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1470 b subtracted; 33,985 points over 53.2489 d, white noise 24870 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.81804 d | 14050 | 1.81 | 6.704 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 15.27624 d | 6013 | 5.75 | 5.834 | 4 | alias (single event: one transit carries 69% of the SNR²) |
| 4.300429 d | 8776 | 1.12 | 5.8 | 10 | candidate |
| 1.829924 d | 6310 | 0.785 | 5.675 | 26 | candidate |
| 6.206107 d | 11200 | 0.742 | 5.606 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1470 b subtracted; 64,585 points over 1459.45 d, white noise 322.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.833772 d | 116.6 | 0.832 | 5.814 | 0 |  (0 transits with data) |
| 13.35504 d | 151.3 | 0.881 | 5.683 | 0 |  (0 transits with data) |
| 12.56209 d | 125.9 | 1.15 | 5.51 | 32 | candidate |
| 10.14242 d | 109.9 | 1.16 | 5.367 | 49 | candidate |
| 2.88307 d | 77.07 | 0.625 | 5.139 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

