# TIC 46432937

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 46432937 | 6 | 30 min, 10 min, 2 min | 73,826 | 2458468 to 2461345 |

## TIC 46432937 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 102 | 101 | 0.551 | 0.23164 +0.00597 −0.00438 | 84.33 +0.15 −0.17 | 0.820 +0.020 −0.016 | 8.31 +0.07 −0.06 | 1.223 +0.009 −0.010 | 53657 +2803 −2010 | ok, not converged, 101 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 101 times over 7.9 yr; T0 2460603.370160 ± 0.000038, P 1.44044522 ± 5.4e-8 d; χ²ᵣ 0.7938, scatter 0.4878 min (median error 0.551 min). No flag.

No period stands out in the O − C.

Period change (not significant): -0.03403 ± 6.97 ms/yr (ΔBIC 4.615).

![O − C of TIC 46432937 b](figures/TIC_46432937_b_oc.svg)

**Transits and velocities in one fit** (81 velocities: Gaia RVS, 73; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 8): K 837.80 +4.00 −4.00 m/s, mass 3.1820 +0.0880 −0.0900 M Jup (1011.0 M⊕), e 0.003 +0.004 −0.002 (consistent with zero: under 0.012 at 95%). The catalogue: K 837.1 m/s, 3.2 M Jup, e 0.009.

![TIC 46432937 b folded, TESS](figures/TIC_46432937_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 46432937 b subtracted; 72,937 points over 2876.93 d, white noise 4174 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.00036 d | 2196 | 1.65 | 6.378 | 4 | candidate |
| 55.33588 d | 2358 | 1.65 | 6.179 | 3 | candidate |
| 8.171638 d | 1838 | 0.587 | 6.063 | 13 | candidate |
| 27.17801 d | 2020 | 1.17 | 5.98 | 6 | candidate |
| 6.815407 d | 1707 | 0.502 | 5.852 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

