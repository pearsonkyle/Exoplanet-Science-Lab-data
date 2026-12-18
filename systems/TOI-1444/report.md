# TOI-1444

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 258514800 | 24 | 2 min | 352,498 | 2458711 to 2460663 |

## TOI-1444 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1055 | folded (SNR 31.2) | — | 0.01285 +0.00056 −0.00058 | 84.65 +3.41 −3.35 | 0.257 +0.151 −0.164 | 2.74 +0.09 −0.08 | 1.310 +0.045 −0.050 | 165 +15 −15 | ok, 264 windows |

TESS: too shallow to time transit by transit; all 1306 transits folded at one period: T0 2459687.18417 ± 0.00114, P 0.4702737 ± 9.53e-7 d, 212 ppm in the fold.

TESS fit: 264 of 1054 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 852.5 m/s, mass < 3.319 M Jup (95%), e held. The catalogue: K 3.02 m/s, 0.01126394 M Jup, e 0.

![TOI-1444 b folded, TESS](figures/TOI-1444_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1444 b subtracted; 350,858 points over 1951.42 d, white noise 1110 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.86772 d | 204.4 | 3.91 | 6.535 | 15 | candidate |
| 52.09043 d | 166.2 | 8.05 | 5.538 | 8 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 4.2σ; another planet's transit or a gap's edge?)) |
| 41.54628 d | 196.3 | 3.44 | 5.266 | 14 | alias |
| 13.60865 d | 155.9 | 1.77 | 4.824 | 31 | candidate |
| 65.09458 d | 191.4 | 6.31 | 4.783 | 6 | alias (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 8.1) |

![Periodogram, TESS](figures/residual_tess.svg)

