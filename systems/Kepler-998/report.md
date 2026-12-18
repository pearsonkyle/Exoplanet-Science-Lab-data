# Kepler-998

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27914290 | 6 | 2 min | 101,069 | 2460313 to 2460584 |
| Kepler | kplr011413812 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-998 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| Kepler | 234 | folded (SNR 35.3) | — | 0.02018 +0.00054 −0.00052 | 85.74 +0.27 −0.31 | 0.861 +0.017 −0.019 | 11.58 +0.58 −0.57 | 2.047 +0.064 −0.057 | 407 +22 −21 | ok, not converged, 233 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 257 transits folded at one period: T0 2455694.04863 ± 0.00179, P 5.6537847 ± 0.000024 d, 313 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 52130 m/s, mass < 661.4 M Jup (95%), e held.

![Kepler-998 b folded, Kepler](figures/Kepler-998_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-998 b subtracted; 100,523 points over 271.472 d, white noise 14910 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.99613 d | 3755 | 4.82 | 5.87 | 4 | candidate |
| 5.167208 d | 2955 | 1.14 | 5.745 | 27 | unstable |
| 40.24204 d | 5451 | 3.04 | 5.467 | 3 | candidate |
| 3.049747 d | 1097 | 4 | 5.444 | 50 | candidate |
| 2.832545 d | 1994 | 1.15 | 5.436 | 53 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-998 b subtracted; 64,576 points over 1459.45 d, white noise 243.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.70979 d | 104 | 4.81 | 5.321 | 20 | candidate |
| 3.819883 d | 66.92 | 0.613 | 5.008 | 0 |  (0 transits with data) |
| 4.751608 d | 50.93 | 1.26 | 4.916 | 150 | alias |
| 0.9359669 d | 47.51 | 0.28 | 4.891 | 0 |  (0 transits with data) |
| 3.938414 d | 44.1 | 1.28 | 4.776 | 208 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

