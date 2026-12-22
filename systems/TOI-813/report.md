# TOI-813

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 55525572 | 42 | 30 min, 2 min | 632,598 | 2458327 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 42 sectors; 5-95 % range 0.9826 ppt. ZTF: none (south of its sky, or too bright).

## TOI-813 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 13 | 6.29 | 0.03337 +0.00038 −0.00036 | 89.72 +0.17 −0.15 | 0.242 +0.112 −0.144 | 49.00 +1.16 −1.73 | 13.147 +0.068 −0.069 | 1114 +26 −24 | ok, 13 windows |

**All missions on one line:** 13 times over 6.9 yr; T0 2459629.213400 ± 0.001220, P 83.89597408 ± 1.3e-4 d; χ²ᵣ 0.8689, scatter 6.174 min (median error 6.29 min). No flag.

No period stands out in the O − C.

Period change (not significant): 3909 ± 11200 ms/yr (ΔBIC 2.442).

![O − C of TOI-813 b](figures/TOI-813_b_oc.svg)

**Transits and velocities in one fit** (18 velocities: HARPS post-2015, 18; left out as too coarse for this planet: Gaia RVS): K 10.27 +2.11 −2.03 m/s, mass 0.2637 +0.0534 −0.0528 M Jup (83.8 M⊕), e 0.124 +0.090 −0.085 (consistent with zero: under 0.273 at 95%).

![TOI-813 b folded, TESS](figures/TOI-813_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-813 b subtracted; 629,766 points over 2718.86 d, white noise 902.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.58611 d | 132 | 5.63 | 5.941 | 20 | candidate (one transit deviates (epoch 3, 5.3σ; another planet's transit or a gap's edge?)) |
| 77.04655 d | 229.7 | 1.87 | 5.823 | 16 | unstable (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 7.2) |
| 62.55583 d | 172.3 | 3.76 | 5.486 | 14 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 3, 6.3σ; another planet's transit or a gap's edge?)) |
| 97.10463 d | 198.2 | 3.14 | 5.267 | 12 | unstable (single event: one transit carries 60% of the SNR²) |
| 53.22504 d | 136.3 | 3.87 | 5.253 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

