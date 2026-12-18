# MASCARA-1

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 354619337 | 2 | 2 min | 30,595 | 2459797 to 2460559 |

## MASCARA-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | 20 | 0.317 | 0.07987 +0.00015 −0.00014 | 88.10 +0.94 −0.81 | 0.141 +0.058 −0.069 | 4.26 +0.03 −0.04 | 4.175 +0.006 −0.005 | 6379 +24 −23 | ok, not converged, 20 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 20 times over 2.1 yr; T0 2460208.700906 ± 0.000054, P 2.14876989 ± 3.1e-7 d; χ²ᵣ 1.173, scatter 0.3347 min (median error 0.317 min). No flag.

No period stands out in the O − C.

Period change (not significant): -872.2 ± 1260 ms/yr (ΔBIC 2.433).

![O − C of MASCARA-1 b](figures/MASCARA-1_b_oc.svg)

**Transits and velocities in one fit** (528 velocities: Gaia RVS, 30; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 498): the amplitude is not measured: K < 771.8 m/s, mass < 7.249 M Jup (95%), e 0.060 +0.166 −0.045 (consistent with zero: under 0.348 at 95%). The catalogue: K 400 m/s, 3.7 M Jup, e 0.00034.

![MASCARA-1 b folded, TESS](figures/MASCARA-1_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** MASCARA-1 b subtracted; 30,435 points over 762.103 d, white noise 381 ppm; periods 0.5 to 30.131 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.148755 d | 191.1 | 4.31 | 9.897 | 22 | residue |
| 1.074362 d | 112.9 | 4.25 | 8.246 | 42 | residue (odd/even depths differ by 5.7σ; odd/even depths differ by 5.3σ (45 and 192 ppm): an eclipsing binary at 2.1487 d?) |
| 4.297396 d | 227.9 | 3.91 | 8.191 | 11 | residue |
| 0.7169509 d | 79.79 | 4.45 | 7.07 | 63 | residue |
| 6.446207 d | 226 | 4.12 | 6.855 | 8 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

