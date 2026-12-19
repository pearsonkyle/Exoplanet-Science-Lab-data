# TOI-2040

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 427730490 | 8 | 30 min, 2 min | 67,133 | 2458765 to 2460663 |

## TOI-2040 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | 45 | 0.909 | 0.10841 +0.00077 −0.00085 | 88.37 +0.38 −0.28 | 0.315 +0.048 −0.071 | 11.45 +0.22 −0.20 | 2.669 +0.011 −0.012 | 11752 +167 −184 | ok, not converged, 45 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 45 times over 5.2 yr; T0 2459813.721867 ± 0.000085, P 3.86085569 ± 5.1e-7 d; χ²ᵣ 1.01, scatter 0.9685 min (median error 0.909 min). No flag.

No period stands out in the O − C.

Period change (not significant): 31 ± 54.8 ms/yr (ΔBIC 3.483).

![O − C of TOI-2040 b](figures/TOI-2040_b_oc.svg)

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 796.9 m/s, mass < 5.707 M Jup (95%), e held. The catalogue: K 107.5 m/s, 0.781 M Jup, e 0.109.

![TOI-2040 b folded, TESS](figures/TOI-2040_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2040 b subtracted; 66,714 points over 1898.07 d, white noise 1053 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.25488 d | 1543 | 0.833 | 6.725 | 2 | candidate |
| 38.94563 d | 627.5 | 3.05 | 6.141 | 4 | candidate |
| 2.177001 d | 231.3 | 0.764 | 4.992 | 40 | alias |
| 17.00116 d | 338.9 | 2.47 | 4.824 | 10 | candidate |
| 12.46935 d | 309.4 | 2.04 | 4.766 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

