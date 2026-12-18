# TOI-1448

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 343628284 | 8 | 2 min, 30 min | 112,373 | 2458711 to 2460610 |

## TOI-1448 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | folded (SNR 14.6) | — | 0.06415 +0.00229 −0.00253 | 89.60 +0.27 −0.30 | 0.213 +0.147 −0.145 | 30.38 +1.00 −1.04 | 2.115 +0.055 −0.064 | 4115 +299 −318 | ok, 22 windows |

TESS: too shallow to time transit by transit; all 30 transits folded at one period: T0 2459662.47016 ± 0.00182, P 8.1122102 ± 0.000027 d, 4200 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 25720 m/s, mass < 152 M Jup (95%), e held. The catalogue: K 12.5 m/s, 0.06135386 M Jup, e 0.36.

![TOI-1448 b folded, TESS](figures/TOI-1448_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1448 b, TOI-1448.01 subtracted; 111,831 points over 1898.94 d, white noise 8643 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.666204 d | 4189 | 0.259 | 6.092 | 25 | unstable |
| 2.063476 d | 2854 | 0.184 | 5.916 | 75 | candidate |
| 0.9560164 d | 1959 | 0.18 | 5.793 | 161 | candidate |
| 10.69167 d | 6668 | 0.22 | 5.761 | 12 | candidate |
| 4.887718 d | 2511 | 0.532 | 5.512 | 30 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

