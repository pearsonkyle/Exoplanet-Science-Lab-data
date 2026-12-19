# TOI-1839

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 381714186 | 3 | 2 min | 40,176 | 2458930 to 2459692 |

## TOI-1839 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | folded (SNR 14.5) | — | 0.02309 +0.00098 −0.00093 | 86.61 +1.70 −1.34 | 0.354 +0.126 −0.174 | 5.97 +0.20 −0.18 | 1.752 +0.069 −0.073 | 533 +46 −42 | ok, 38 windows |

TESS: too shallow to time transit by transit; all 56 transits folded at one period: T0 2459311.51278 ± 0.00133, P 1.4237688 ± 0.00000859 d, 615 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 1.975 +0.185 −0.176 g/cm³, every a/R★ from it): Rp/R★ 0.02344 +0.00119 −0.00131, i 86.43 +1.84 −1.27°, b 0.370 +0.125 −0.186, a/R★ 5.96 +0.18 −0.18.

**Transits and velocities in one fit** (33 velocities: HARPS post-2015, 33; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 10.86 m/s, mass < 0.05264 M Jup (95%), e 0.138 +0.157 −0.098 (consistent with zero: under 0.435 at 95%). The catalogue: K 4.44 m/s, 0.0223391 M Jup. Also fitted as velocity signals: TOI-1839 c (K 2.5 m/s).

![TOI-1839 b folded, TESS](figures/TOI-1839_b_tess_fold.svg)

## TOI-1839 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | folded (SNR 10.5) | — | 0.02370 +0.00142 −0.00129 | 87.98 +1.14 −0.75 | 0.420 +0.145 −0.236 | 11.89 +0.39 −0.35 | 2.407 +0.165 −0.170 | 562 +69 −59 | ok, 14 windows |

TESS: too shallow to time transit by transit; all 20 transits folded at one period: T0 2459311.98308 ± 0.00225, P 4.0239387 ± 0.0000412 d, 602 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 1.975 +0.185 −0.176 g/cm³, every a/R★ from it): Rp/R★ 0.02370 +0.00142 −0.00138, i 88.06 +1.06 −0.78°, b 0.406 +0.151 −0.217, a/R★ 11.91 +0.36 −0.36.

**Transits and velocities in one fit** (33 velocities: HARPS post-2015, 33; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 8.979 m/s, mass < 0.05349 M Jup (95%), e 0.312 +0.309 −0.218 (consistent with zero: under 0.81 at 95%). The catalogue: K 2.67 m/s, 0.01887811 M Jup. Also fitted as velocity signals: TOI-1839 b (K 5.7 m/s).

![TOI-1839 c folded, TESS](figures/TOI-1839_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1839 b, TOI-1839 c subtracted; 40,010 points over 761.283 d, white noise 1186 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.13239 d | 1398 | 3.19 | 7.603 | 1 |  (1 transit with data) |
| 29.3095 d | 811.1 | 4.16 | 7.574 | 2 | candidate (single event: one transit carries 84% of the SNR²) |
| 39.06994 d | 734.1 | 3.12 | 7.161 | 3 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 16, 3.6σ; another planet's transit or a gap's edge?)) |
| 23.44529 d | 642.1 | 3.86 | 7.13 | 3 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 26, 3.6σ; another planet's transit or a gap's edge?)) |
| 9.018953 d | 348 | 5.91 | 6.955 | 6 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 69, 4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

