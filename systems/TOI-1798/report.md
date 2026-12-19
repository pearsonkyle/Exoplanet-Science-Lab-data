# TOI-1798

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 198153540 | 7 | 2 min | 89,520 | 2458739 to 2460424 |

## TOI-1798.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 14.2) | — | 0.02509 +0.00082 −0.00088 | 89.53 +0.30 −0.42 | 0.164 +0.140 −0.107 | 19.95 +0.59 −0.72 | 3.085 +0.090 −0.078 | 630 +42 −44 | ok, 15 windows |

TESS: too shallow to time transit by transit; all 26 transits folded at one period: T0 2459583.85611 ± 0.00272, P 8.0215417 ± 0.0000448 d, 584 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.282 +0.235 −0.258 g/cm³, every a/R★ from it): Rp/R★ 0.02508 +0.00087 −0.00095, i 89.48 +0.37 −0.44°, b 0.179 +0.146 −0.126, a/R★ 19.80 +0.66 −0.77.

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 562.2 m/s, mass < 5.298 M Jup (95%), e held. The catalogue: K 2.3 m/s, 0.02045129 M Jup, e 0.

![TOI-1798.01 folded, TESS](figures/TOI-1798.01_tess_fold.svg)

## TOI-1798.02

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 288 | folded (SNR 18.2) | — | 0.01622 +0.00049 −0.00051 | 86.83 +2.15 −3.19 | 0.156 +0.149 −0.104 | 2.83 +0.09 −0.10 | 1.207 +0.034 −0.031 | 263 +16 −16 | ok, not converged, 288 windows |

TESS: too shallow to time transit by transit; all 417 transits folded at one period: T0 2459580.98334 ± 0.00108, P 0.4378106 ± 9.73e-7 d, 282 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.282 +0.235 −0.258 g/cm³, every a/R★ from it): Rp/R★ 0.01560 +0.00130 −0.00126, i 84.49 +3.75 −4.60°, b 0.273 +0.225 −0.186, a/R★ 2.85 +0.10 −0.11.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 209.8 m/s, mass < 0.7243 M Jup (95%), e held. The catalogue: K 5.24 m/s, 0.01761957 M Jup, e 0.

![TOI-1798.02 folded, TESS](figures/TOI-1798.02_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1798.01, TOI-1798.02 subtracted; 89,143 points over 1684.86 d, white noise 1312 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 6.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.1379 d | 589.5 | 3.99 | 8.437 | 5 | candidate (one transit deviates (epoch 25, -4.2σ; another planet's transit or a gap's edge?)) |
| 92.37838 d | 725 | 4.7 | 7.989 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 46.18919 d | 725 | 4.7 | 7.989 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 61.58559 d | 724.8 | 4.7 | 7.987 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 18.58402 d | 434.6 | 2.32 | 6.888 | 8 | alias (one transit deviates (epoch 90, 3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

