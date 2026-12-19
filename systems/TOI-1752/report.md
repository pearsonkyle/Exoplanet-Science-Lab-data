# TOI-1752

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 287139872 | 42 | 2 min | 627,167 | 2458683 to 2460663 |

## TOI-1752 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 942 | folded (SNR 27.3) | — | 0.03285 +0.00115 −0.00116 | 82.94 +0.66 −0.61 | 0.749 +0.030 −0.039 | 6.10 +0.30 −0.26 | 0.840 +0.026 −0.025 | 1079 +77 −75 | ok, not converged, 314 windows |

TESS: too shallow to time transit by transit; all 1182 transits folded at one period: T0 2459673.02051 ± 0.000723, P 0.9351880 ± 0.00000118 d, 1050 ppm in the fold.

TESS fit: 314 of 942 windows fitted (one in 3), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 4.949 +0.767 −0.624 g/cm³, every a/R★ from it): Rp/R★ 0.03643 +0.00410 −0.00352, i 82.34 +0.93 −0.82°, b 0.814 +0.078 −0.084, a/R★ 6.12 +0.30 −0.27.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 6491 m/s, mass < 21.26 M Jup (95%), e held.

![TOI-1752 b folded, TESS](figures/TOI-1752_b_tess_fold.svg)

## TOI-1752 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | folded (SNR 7.5) | — | 0.02813 +0.00217 −0.00215 | 89.73 +0.18 −0.22 | 0.305 +0.237 −0.205 | 64.54 +2.96 −2.50 | 3.760 +0.226 −0.405 | 791 +127 −116 | ok, 28 windows |

TESS: too shallow to time transit by transit; all 38 transits folded at one period: T0 2459686.03794 ± 0.00565, P 32.7131553 ± 0.000324 d, 751 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 4.949 +0.767 −0.624 g/cm³, every a/R★ from it): Rp/R★ 0.02937 +0.00290 −0.00322, i 89.57 +0.22 −0.14°, b 0.488 +0.149 −0.248, a/R★ 65.42 +3.22 −2.88.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 5380 m/s, mass < 59.09 M Jup (95%), e held.

![TOI-1752 c folded, TESS](figures/TOI-1752_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1752 b, TOI-1752 c subtracted; 624,348 points over 1979.43 d, white noise 5030 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.73705 d | 1276 | 2.78 | 5.773 | 9 | candidate |
| 32.69744 d | 614.1 | 3.56 | 5.769 | 29 | residue |
| 38.89185 d | 828 | 2.93 | 5.705 | 19 | candidate |
| 94.56515 d | 1175 | 3.63 | 5.306 | 7 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 19, 3.4σ; another planet's transit or a gap's edge?)) |
| 35.77244 d | 1224 | 0.771 | 4.866 | 24 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

