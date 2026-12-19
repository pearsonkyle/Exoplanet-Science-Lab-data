# TOI-1836

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 207468071 | 15 | 30 min, 2 min | 180,797 | 2458739 to 2460663 |

## TOI-1836 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | 15 | 1.95 | 0.04669 +0.00029 −0.00032 | 88.63 +0.18 −0.15 | 0.511 +0.039 −0.053 | 21.47 +0.73 −0.61 | 6.625 +0.032 −0.033 | 2180 +28 −30 | ok, 15 windows |

**All missions on one line:** 15 times over 4.7 yr; T0 2459850.302705 ± 0.000445, P 20.38080928 ± 1.5e-5 d; χ²ᵣ 1.678, scatter 2.294 min (median error 1.95 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2307 ± 1920 ms/yr (ΔBIC 0.2906).

![O − C of TOI-1836 b](figures/TOI-1836_b_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 0.420 +0.042 −0.037 g/cm³, every a/R★ from it): Rp/R★ 0.04684 +0.00037 −0.00041, i 88.54 +0.18 −0.16°, b 0.533 +0.039 −0.051, a/R★ 20.97 +0.68 −0.64.

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 540.1 m/s, mass < 8.69 M Jup (95%), e held. The catalogue: K 7.5 m/s, 0.121 M Jup, e 0.

![TOI-1836 b folded, TESS](figures/TOI-1836_b_tess_fold.svg)

## TOI-1836 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 166 | folded (SNR 20.1) | — | 0.01641 +0.00059 −0.00058 | 78.02 +0.60 −0.60 | 0.863 +0.015 −0.016 | 4.16 +0.15 −0.15 | 1.793 +0.062 −0.062 | 269 +20 −19 | ok, not converged, 165 windows |

TESS: too shallow to time transit by transit; all 225 transits folded at one period: T0 2459700.66779 ± 0.00147, P 1.7727474 ± 0.0000047 d, 227 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 0.420 +0.042 −0.037 g/cm³, every a/R★ from it): Rp/R★ 0.01670 +0.00080 −0.00092, i 77.83 +0.58 −0.56°, b 0.869 +0.017 −0.019, a/R★ 4.12 +0.13 −0.13.

**Transits and velocities in one fit** (24 velocities: Gaia RVS, 24): the sets are too coarse for this planet: K < 421.9 m/s, mass < 3.121 M Jup (95%), e held.

![TOI-1836 c folded, TESS](figures/TOI-1836_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1836 b, TOI-1836 c subtracted; 179,771 points over 1924.11 d, white noise 742.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.82282 d | 241 | 3.63 | 6.521 | 10 | candidate (one transit deviates (epoch 33, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (423 and 139 ppm): an eclipsing binary at 57.6456 d?) |
| 30.01309 d | 153.8 | 6.29 | 6.518 | 10 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 57, 5.4σ; another planet's transit or a gap's edge?)) |
| 13.95754 d | 78.89 | 8.8 | 6.37 | 24 | candidate (inconsistent depths: χ²/dof 5.0) |
| 28.06336 d | 109.1 | 9.39 | 6.075 | 11 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 61, 6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.4σ (206 and 73 ppm): an eclipsing binary at 56.1267 d?) |
| 78.77461 d | 185.1 | 6.36 | 5.539 | 5 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 12, 4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

