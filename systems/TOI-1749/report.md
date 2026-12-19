# TOI-1749

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 233602827 | 37 | 2 min | 579,255 | 2458683 to 2460663 |

## TOI-1749 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 344 | folded (SNR 12.6) | — | 0.02115 +0.00109 −0.00096 | 86.73 +0.37 −0.34 | 0.651 +0.046 −0.055 | 11.40 +0.48 −0.43 | 1.264 +0.043 −0.049 | 447 +47 −40 | ok, 344 windows |

TESS: too shallow to time transit by transit; all 413 transits folded at one period: T0 2459673.36599 ± 0.00114, P 2.3889121 ± 0.00000475 d, 454 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 5.071 +0.577 −0.523 g/cm³, every a/R★ from it): Rp/R★ 0.01982 +0.00381 −0.00427, i 86.25 +1.02 −0.63°, b 0.757 +0.110 −0.204, a/R★ 11.52 +0.42 −0.41.

**Transits and velocities in one fit** (48 velocities: Gaia RVS, 48): the sets are too coarse for this planet: K < 1978 m/s, mass < 9.042 M Jup (95%), e held.

![TOI-1749 b folded, TESS](figures/TOI-1749_b_tess_fold.svg)

## TOI-1749 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 182 | folded (SNR 28.7) | — | 0.03445 +0.00078 −0.00088 | 89.08 +0.54 −0.45 | 0.283 +0.124 −0.161 | 17.39 +0.60 −0.61 | 1.951 +0.059 −0.049 | 1187 +55 −60 | ok, not converged, 181 windows |

TESS: too shallow to time transit by transit; all 228 transits folded at one period: T0 2459673.54468 ± 0.00168, P 4.4891495 ± 0.0000132 d, 1170 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 5.071 +0.577 −0.523 g/cm³, every a/R★ from it): Rp/R★ 0.03734 +0.00172 −0.00170, i 88.75 +0.54 −0.38°, b 0.382 +0.106 −0.159, a/R★ 17.55 +0.64 −0.63.

**Transits and velocities in one fit** (49 velocities: Gaia RVS, 49): the sets are too coarse for this planet: K < 1840 m/s, mass < 10.63 M Jup (95%), e held.

![TOI-1749 c folded, TESS](figures/TOI-1749_c_tess_fold.svg)

## TOI-1749 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 85 | folded (SNR 24.1) | — | 0.04112 +0.00096 −0.00093 | 88.52 +0.12 −0.12 | 0.716 +0.028 −0.032 | 27.65 +1.11 −1.05 | 1.890 +0.037 −0.035 | 1691 +80 −76 | ok, 85 windows |

TESS: too shallow to time transit by transit; all 116 transits folded at one period: T0 2459674.65098 ± 0.00161, P 9.0447037 ± 0.0000254 d, 1500 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 5.071 +0.577 −0.523 g/cm³, every a/R★ from it): Rp/R★ 0.03898 +0.00183 −0.00190, i 88.52 +0.13 −0.13°, b 0.721 +0.043 −0.044, a/R★ 27.99 +1.02 −1.00.

**Transits and velocities in one fit** (51 velocities: Gaia RVS, 51): the sets are too coarse for this planet: K < 2527 m/s, mass < 18.36 M Jup (95%), e held.

![TOI-1749 d folded, TESS](figures/TOI-1749_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1749 b, TOI-1749 c, TOI-1749 d subtracted; 576,886 points over 1979.43 d, white noise 3712 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.32308 d | 558.3 | 2.07 | 5.846 | 30 | candidate |
| 53.05663 d | 1014 | 1.14 | 5.613 | 15 | candidate |
| 9.870875 d | 394.4 | 1.4 | 5.609 | 84 | unstable |
| 41.98627 d | 954.7 | 0.816 | 5.463 | 23 | candidate |
| 67.56787 d | 618.1 | 2.65 | 4.8 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

