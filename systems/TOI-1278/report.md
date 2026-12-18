# TOI-1278

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 163539739 | 6 | 2 min | 95,859 | 2458711 to 2460584 |

## TOI-1278 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 12 | 2.43 | 0.36419 +0.16555 −0.11895 | 88.20 +0.19 −0.25 | 1.245 +0.174 −0.133 | 39.27 +1.18 −1.03 | 1.599 +0.045 −0.038 | 132634 +147985 −72493 | ok, 12 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 12 times over 5.1 yr; T0 2459898.918751 ± 0.000461, P 14.47510374 ± 9.8e-6 d; χ²ᵣ 0.5986, scatter 1.675 min (median error 2.43 min). No flag.

No period stands out in the O − C.

Period change (not significant): 127.4 ± 1120 ms/yr (ΔBIC 2.472).

![O − C of TOI-1278 b](figures/TOI-1278_b_oc.svg)

**Transits and velocities in one fit** (57 velocities: Gaia RVS, 57): K 2204.00 +467.00 −438.00 m/s, mass 17.9600 +3.6700 −3.6500 M Jup (5709.0 M⊕), e 0.097 +0.052 −0.061 (consistent with zero: under 0.199 at 95%). The catalogue: K 2306 m/s, 18.5 M Jup, e 0.013.

![TOI-1278 b folded, TESS](figures/TOI-1278_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1278 b subtracted; 95,335 points over 1872.97 d, white noise 3370 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 5.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.18274 d | 1249 | 3.21 | 5.569 | 5 | unstable |
| 4.717784 d | 635.4 | 1.55 | 5.456 | 29 | unstable |
| 8.753213 d | 1031 | 0.955 | 5.267 | 16 | unstable |
| 14.55304 d | 619.4 | 3.12 | 4.884 | 11 | residue |
| 7.944404 d | 451.4 | 3.13 | 4.388 | 17 | alias (one transit deviates (epoch 1, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (115 and 747 ppm): an eclipsing binary at 15.8888 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

