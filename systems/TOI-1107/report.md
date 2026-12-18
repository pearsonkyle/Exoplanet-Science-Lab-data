# TOI-1107

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 394561119 | 8 | 30 min, 2 min | 88,889 | 2458599 to 2460855 |

## TOI-1107 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | 43 | 1.02 | 0.07387 +0.00031 −0.00032 | 87.69 +0.94 −0.67 | 0.258 +0.069 −0.102 | 6.55 +0.13 −0.12 | 4.866 +0.014 −0.017 | 5457 +46 −47 | ok, not converged, 43 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 43 times over 6.1 yr; T0 2459772.445084 ± 0.000117, P 4.07823835 ± 7.2e-7 d; χ²ᵣ 0.9365, scatter 1.258 min (median error 1.02 min). No flag.

No period stands out in the O − C.

Period change (not significant): -116.3 ± 63.4 ms/yr (ΔBIC 0.3941).

![O − C of TOI-1107 b](figures/TOI-1107_b_oc.svg)

**Transits and velocities in one fit** (55 velocities: Gaia RVS, 35; CORALIE14 CORALIE · DRS 3.3.12, 20): the amplitude is not measured: K < 742.7 m/s, mass < 7.052 M Jup (95%), e 0.072 +0.214 −0.054 (consistent with zero: under 0.586 at 95%). The catalogue: K 349 m/s, 3.35 M Jup, e 0.025.

![TOI-1107 b folded, TESS](figures/TOI-1107_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1107 b subtracted; 88,420 points over 2255.61 d, white noise 973.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.3167 d | 512.6 | 7.69 | 7.093 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 54.91156 d | 512.3 | 7.69 | 7.093 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 89.23129 d | 511.8 | 7.69 | 7.092 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 71.38503 d | 511.8 | 7.69 | 7.092 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 99.08268 d | 524.8 | 12.7 | 6.742 | 2 | alias (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

