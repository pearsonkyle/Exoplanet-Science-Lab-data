# Kepler-989

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123357893 | 10 | 2 min | 168,511 | 2459391 to 2460559 |
| Kepler | kplr010187159 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-989 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 168 | folded (SNR 44.9) | — | 0.02944 +0.00072 −0.00073 | 87.47 +0.12 −0.13 | 0.879 +0.013 −0.014 | 19.88 +0.73 −0.73 | 1.639 +0.055 −0.041 | 867 +43 −43 | ok, 165 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 182 transits folded at one period: T0 2455694.56949 ± 0.00139, P 7.9643242 ± 0.0000263 d, 617 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 19680 m/s, mass < 194.3 M Jup (95%), e held.

![Kepler-989 b folded, Kepler](figures/Kepler-989_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-989 b subtracted; 167,754 points over 1168.55 d, white noise 11140 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.58911 d | 6473 | 1.98 | 6.152 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 7.103409 d | 2965 | 0.618 | 5.859 | 33 | alias |
| 15.83956 d | 4499 | 0.621 | 5.297 | 13 | alias |
| 17.00306 d | 3528 | 0.628 | 4.928 | 16 | candidate |
| 0.9932453 d | 1315 | 0.313 | 4.913 | 236 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-989 b subtracted; 64,576 points over 1459.45 d, white noise 274.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.61318 d | 158.2 | 2.7 | 6.547 | 30 | candidate |
| 2.897668 d | 84.24 | 0.539 | 5.877 | 0 |  (0 transits with data) |
| 5.723083 d | 85.29 | 0.98 | 5.769 | 0 |  (0 transits with data) |
| 4.315641 d | 61.46 | 1.34 | 5.626 | 213 | alias (one transit deviates (epoch 328, 4.3σ; another planet's transit or a gap's edge?)) |
| 5.836899 d | 57.12 | 1.97 | 5.548 | 229 | alias (inconsistent depths: χ²/dof 1.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

