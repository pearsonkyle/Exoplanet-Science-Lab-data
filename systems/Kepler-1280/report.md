# Kepler-1280

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009026749 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1280 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 22 | folded (SNR 12.2) | — | 0.01203 +0.00047 −0.00047 | 88.97 +0.13 −0.15 | 0.677 +0.055 −0.053 | 37.84 +2.22 −2.30 | 10.100 +0.325 −0.360 | 145 +12 −11 | ok, 22 windows |

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455679.90219 ± 0.00903, P 66.5585419 ± 0.00143 d, 115 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 25670 m/s, mass < 781.9 M Jup (95%), e held.

![Kepler-1280 b folded, Kepler](figures/Kepler-1280_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1280 b subtracted; 64,580 points over 1459.45 d, white noise 180.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.66297 d | 52.56 | 3.92 | 6.467 | 77 | candidate |
| 0.9731374 d | 20.5 | 1.28 | 6.049 | 814 | alias |
| 6.090773 d | 52.71 | 1.21 | 5.995 | 104 | candidate |
| 4.541253 d | 52.9 | 0.863 | 5.968 | 0 |  (0 transits with data) |
| 2.108452 d | 40.61 | 0.671 | 5.908 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

