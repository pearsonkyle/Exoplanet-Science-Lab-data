# TOI-286

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 150030205 | 44 | 2 min | 717,794 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 11.03 d in 3 of 44 sectors; 5-95 % range 0.7018 ppt. ZTF: none (south of its sky, or too bright). Rotation period: **11.03 d** (TESS).

## TOI-286 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 222 | folded (SNR 37.1) | — | 0.01704 +0.00036 −0.00034 | 87.26 +0.26 −0.23 | 0.666 +0.031 −0.037 | 13.94 +0.58 −0.52 | 1.902 +0.025 −0.022 | 290 +13 −11 | ok, 111 windows |

TESS: too shallow to time transit by transit; all 280 transits folded at one period: T0 2459685.84903 ± 0.00167, P 4.5117288 ± 0.00000961 d, 259 ppm in the fold.

TESS fit: 111 of 222 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.580 +0.295 −0.269 g/cm³, every a/R★ from it): Rp/R★ 0.01676 +0.00062 −0.00069, i 87.31 +0.27 −0.27°, b 0.661 +0.041 −0.050, a/R★ 14.06 +0.51 −0.51.

**Transits and velocities in one fit** (51 velocities: HARPS post-2015, 6; ESPRESSO18 SINGLEHR11 · DRS 3.3.10, 15; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 30; left out as too coarse for this planet: Gaia RVS): K 2.00 +0.53 −0.53 m/s, mass 0.0141 +0.0037 −0.0039 M Jup (4.5 M⊕), e 0.176 +0.100 −0.117 (consistent with zero: under 0.333 at 95%). The catalogue: K 1.98 m/s, 0.01425297 M Jup, e 0. Also fitted as velocity signals: TOI-286 c (K 0.4 m/s).

![TOI-286 b folded, TESS](figures/TOI-286_b_tess_fold.svg)

## TOI-286 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | 26 | 8.71 | 0.02197 +0.00038 −0.00040 | 89.58 +0.10 −0.09 | 0.432 +0.070 −0.087 | 59.30 +2.40 −2.37 | 4.695 +0.056 −0.045 | 483 +17 −17 | ok, 26 windows |

**All missions on one line:** 26 times over 7.2 yr; T0 2459564.599036 ± 0.001200, P 39.36182109 ± 5.8e-5 d; χ²ᵣ 1.188, scatter 16.08 min (median error 8.71 min). No flag.

No period stands out in the O − C.

Period change (not significant): 510.3 ± 5050 ms/yr (ΔBIC 3.246).

![O − C of TOI-286 c](figures/TOI-286_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.580 +0.295 −0.269 g/cm³, every a/R★ from it): Rp/R★ 0.02151 +0.00058 −0.00056, i 89.58 +0.10 −0.09°, b 0.437 +0.071 −0.092, a/R★ 59.57 +2.18 −2.15.

**Transits and velocities in one fit** (52 velocities: HARPS post-2015, 6; ESPRESSO18 SINGLEHR11 · DRS 3.3.10, 15; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 31; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 1.563 m/s, mass < 0.02171 M Jup (95%), e 0.182 +0.220 −0.111 (consistent with zero: under 0.555 at 95%). The catalogue: K 0.79 m/s, 0.01170443 M Jup, e 0. Also fitted as velocity signals: TOI-286 b (K 2.0 m/s).

![TOI-286 c folded, TESS](figures/TOI-286_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-286 b, TOI-286 c subtracted; 714,483 points over 2720.54 d, white noise 652.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.90309 d | 308.2 | 1.98 | 7.573 | 7 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 25, 8.0σ; another planet's transit or a gap's edge?)) |
| 95.18091 d | 255.9 | 1.87 | 7.056 | 8 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 9, 12.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.5σ (399 and 138 ppm): an eclipsing binary at 190.3618 d?) |
| 57.31444 d | 272.2 | 0.877 | 6.932 | 15 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 15, 13.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (488 and 104 ppm): an eclipsing binary at 114.6289 d?) |
| 70.00221 d | 240.5 | 1.32 | 6.764 | 12 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 12, 13.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.5σ (93 and 354 ppm): an eclipsing binary at 140.0044 d?) |
| 97.6947 d | 240 | 1.6 | 6.488 | 9 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 8, 12.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (48 and 344 ppm): an eclipsing binary at 195.3894 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

