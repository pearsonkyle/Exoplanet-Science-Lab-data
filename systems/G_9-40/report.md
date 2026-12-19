# G 9-40

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 203214081 | 5 | 2 min, 3 min | 64,309 | 2459500 to 2461063 |
| K2 | ktwo212048748 | 1 | 29 min | 3,447 | 2458096 to 2458175 |

## G 9-40 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | 15 | 3.34 | 0.05987 +0.00151 −0.00137 | 88.77 +0.16 −0.16 | 0.623 +0.052 −0.057 | 28.91 +1.37 −1.23 | 1.301 +0.030 −0.032 | 3584 +183 −163 | ok, 15 windows |
| K2 | 13 | 12 | 0.926 | 0.05893 +0.00076 −0.00094 | 88.82 +0.16 −0.14 | 0.601 +0.044 −0.059 | 29.09 +1.29 −1.18 | 1.318 +0.022 −0.020 | 3472 +90 −110 | ok, 12 windows |

**All missions on one line:** 27 times over 8.1 yr; T0 2458302.413073 ± 0.000165, P 5.74599870 ± 1.9e-6 d; χ²ᵣ 0.8748, scatter 2.503 min (median error 1.96 min). No flag.

No period stands out in the O − C.

Period change (not significant): 270.4 ± 255 ms/yr (ΔBIC 2.173).

![O − C of G 9-40 b](figures/G_9-40_b_oc.svg)

**K2 and TESS in one fit** (K2 12 transits, TESS 15 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.05927 +0.00072 −0.00069, i 88.79 +0.14 −0.15°, P 5.7459984483 d (+2.1e-6 −2.2e-6), converged. Each mission alone: K2 0.0589272 ± 0.00085, TESS 0.0598703 ± 0.00144 (0.56σ apart).

**Transits and velocities in one fit** (13 velocities: ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 13; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 7.139 m/s, mass < 0.02763 M Jup (95%), e 0.233 +0.119 −0.108 (consistent with zero: under 0.433 at 95%). The catalogue: K 3.22 m/s, 0.01258541 M Jup, e 0.

**Long baseline:** 27 times over 8.102 yr (K2 12, TESS 15): dP/dt 270.4 ± 255 ms/yr (ΔBIC 2.173). No flag.

![All published times of G 9-40 b](figures/G_9-40_b_baseline.svg)

![G 9-40 b folded, TESS](figures/G_9-40_b_tess_fold.svg)

![G 9-40 b folded, K2](figures/G_9-40_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** G 9-40 b subtracted; 64,060 points over 1562.59 d, white noise 2630 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.53865 d | 2656 | 1.16 | 7.165 | 2 | untested (single event: one transit carries 74% of the SNR²) |
| 54.35732 d | 2656 | 1.16 | 7.165 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 18.76552 d | 1857 | 0.794 | 6.464 | 5 | candidate |
| 32.35442 d | 1559 | 1.03 | 6.356 | 5 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 24, -4.0σ; another planet's transit or a gap's edge?)) |
| 3.460218 d | 1253 | 0.266 | 5.851 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** G 9-40 b subtracted; 3,373 points over 79.4326 d, white noise 139.5 ppm; periods 0.5 to 39.716 d; the periodogram's noise floor is SNR 4.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.7504 d | 1419 | 1.99 | 17.92 | 1 | alias (1 transit with data) |
| 15.77164 d | 1848 | 0.603 | 11.95 | 0 | residue (0 transits with data) |
| 2.206753 d | 4927 | 0.269 | 10.89 | 0 | alias (0 transits with data) |
| 2.595138 d | 8297 | 0.237 | 10.85 | 0 | alias (0 transits with data) |
| 3.3715 d | 6882 | 0.309 | 10.82 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

