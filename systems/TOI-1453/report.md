# TOI-1453

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 198390247 | 39 | 2 min | 597,082 | 2458683 to 2460663 |

## TOI-1453 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 198 | folded (SNR 19.5) | — | 0.01560 +0.00049 −0.00049 | 87.62 +0.34 −0.30 | 0.568 +0.050 −0.067 | 13.62 +0.54 −0.46 | 2.040 +0.058 −0.049 | 243 +15 −15 | ok, not converged, 197 windows |

TESS: too shallow to time transit by transit; all 248 transits folded at one period: T0 2459673.27826 ± 0.00178, P 4.3135206 ± 0.0000134 d, 224 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.559 +0.285 −0.245 g/cm³, every a/R★ from it): Rp/R★ 0.01510 +0.00103 −0.00107, i 88.17 +0.96 −0.65°, b 0.435 +0.144 −0.227, a/R★ 13.60 +0.49 −0.45.

**Transits and velocities in one fit** (17 velocities: Gaia RVS, 17): the sets are too coarse for this planet: K < 948.7 m/s, mass < 6.018 M Jup (95%), e held. The catalogue: K 0.61 m/s, 0.00729954 M Jup, e 0.

![TOI-1453 b folded, TESS](figures/TOI-1453_b_tess_fold.svg)

## TOI-1453 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 127 | folded (SNR 47.8) | — | 0.02938 +0.00044 −0.00041 | 87.49 +0.14 −0.14 | 0.788 +0.016 −0.019 | 17.93 +0.63 −0.60 | 1.860 +0.025 −0.022 | 863 +26 −24 | ok, not converged, 127 windows |

TESS: too shallow to time transit by transit; all 167 transits folded at one period: T0 2459672.10622 ± 0.00158, P 6.5886918 ± 0.0000183 d, 732 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.559 +0.285 −0.245 g/cm³, every a/R★ from it): Rp/R★ 0.02987 +0.00070 −0.00066, i 87.53 +0.15 −0.14°, b 0.779 +0.019 −0.023, a/R★ 18.04 +0.65 −0.59.

**Transits and velocities in one fit** (17 velocities: Gaia RVS, 17): the sets are too coarse for this planet: K < 734.4 m/s, mass < 5.482 M Jup (95%), e held. The catalogue: K 1.26 m/s, 0.00928174 M Jup, e 0.

![TOI-1453 c folded, TESS](figures/TOI-1453_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1453 b, TOI-1453 c subtracted; 594,364 points over 1979.43 d, white noise 1070 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.10593 d | 532.8 | 0.541 | 6.189 | 13 | candidate |
| 67.29429 d | 235.4 | 2.75 | 5.897 | 13 | alias (odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (421 and 148 ppm): an eclipsing binary at 134.5886 d?) |
| 95.67066 d | 303.9 | 2.54 | 5.822 | 7 | candidate |
| 52.02242 d | 299.3 | 1.05 | 5.318 | 15 | candidate |
| 20.72596 d | 172 | 1.02 | 4.947 | 43 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

