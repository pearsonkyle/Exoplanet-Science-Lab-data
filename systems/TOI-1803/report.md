# TOI-1803

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 144401492 | 2 | 2 min | 29,791 | 2458900 to 2459664 |

## TOI-1803 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 5 | 7.16 | 0.04083 +0.00205 −0.00187 | 88.65 +0.67 −0.42 | 0.437 +0.129 −0.210 | 18.62 +0.63 −0.65 | 2.447 +0.139 −0.162 | 1667 +172 −150 | ok, 5 windows |

**All missions on one line:** 5 times over 2.1 yr; T0 2459093.421460 ± 0.002580, P 6.29319262 ± 5.2e-5 d; χ²ᵣ 1.861, scatter 7.914 min (median error 7.16 min). No flag.

![O − C of TOI-1803 b](figures/TOI-1803_b_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.091 +0.338 −0.298 g/cm³, every a/R★ from it): Rp/R★ 0.04054 +0.00211 −0.00190, i 88.70 +0.73 −0.44°, b 0.422 +0.137 −0.235, a/R★ 18.63 +0.66 −0.62.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 837.2 m/s, mass < 6.366 M Jup (95%), e held. The catalogue: K 4.4 m/s, 0.03247035 M Jup, e 0.

![TOI-1803 b folded, TESS](figures/TOI-1803_b_tess_fold.svg)

## TOI-1803 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 3.22 | 0.06004 +0.00200 −0.00180 | 88.48 +0.09 −0.10 | 0.793 +0.024 −0.026 | 29.90 +1.12 −1.05 | 2.314 +0.066 −0.062 | 3605 +244 −213 | ok, 4 windows |

**All missions on one line:** 4 times over 2.0 yr; T0 2459117.847654 ± 0.001090, P 12.88582556 ± 4.3e-5 d; χ²ᵣ 0.7979, scatter 3.111 min (median error 3.22 min). No flag.

![O − C of TOI-1803 c](figures/TOI-1803_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.091 +0.338 −0.298 g/cm³, every a/R★ from it): Rp/R★ 0.06016 +0.00181 −0.00181, i 88.50 +0.09 −0.10°, b 0.789 +0.023 −0.025, a/R★ 30.05 +1.06 −1.00.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 336.2 m/s, mass < 3.312 M Jup (95%), e held. The catalogue: K 2.1 m/s, 0.02517081 M Jup, e 0.

![TOI-1803 c folded, TESS](figures/TOI-1803_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1803 b, TOI-1803 c subtracted; 29,696 points over 764.118 d, white noise 1928 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.675986 d | 870.5 | 1.2 | 5.938 | 7 | candidate (single event: one transit carries 52% of the SNR²) |
| 4.15251 d | 581.4 | 1.96 | 5.868 | 10 | candidate |
| 9.441766 d | 1209 | 1.05 | 5.831 | 4 | residue (single event: one transit carries 68% of the SNR²) |
| 3.738092 d | 670.8 | 1.11 | 5.829 | 12 | candidate |
| 2.564097 d | 805.4 | 0.531 | 5.822 | 17 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

