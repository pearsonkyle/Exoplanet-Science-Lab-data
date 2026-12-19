# Kepler-94

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123309556 | 12 | 30 min, 2 min | 169,234 | 2458683 to 2460559 |
| Kepler | kplr010318874 | 37 | 29 min, 59 s | 1,270,853 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 3.782 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 7.574 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 7.163 mmag (an upper bound).

## Kepler-94 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 112 | folded (SNR 16.1) | — | 0.03743 +0.00178 −0.00162 | 84.98 +0.30 −0.31 | 0.839 +0.021 −0.026 | 9.57 +0.38 −0.37 | 1.232 +0.046 −0.051 | 1401 +137 −118 | ok, 112 windows |
| Kepler | 510 | 508 | 1.19 | 0.04052 +0.00036 −0.00027 | 85.52 +0.12 −0.14 | 0.827 +0.008 −0.007 | 10.59 +0.19 −0.21 | 1.147 +0.007 −0.007 | 1642 +30 −22 | ok, not converged, 170 windows |

TESS: too shallow to time transit by transit; all 134 transits folded at one period: T0 2459620.44414 ± 0.000954, P 2.5080651 ± 0.00000442 d, 1210 ppm in the fold.

Kepler fit: 170 of 508 windows fitted (one in 3), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 508 times over 4.0 yr; T0 2455615.079435 ± 0.000036, P 2.50805748 ± 2.8e-7 d; χ²ᵣ 1.124, scatter 1.669 min (median error 1.19 min). No flag.

No period stands out in the O − C.

Period change (not significant): 55.77 ± 47.6 ms/yr (ΔBIC 4.687).

![O − C of Kepler-94 b](figures/Kepler-94_b_oc.svg)

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 1120 m/s, mass < 6.6 M Jup (95%), e held. The catalogue: K 6.11 m/s, 0.034 M Jup, e 0.

![Kepler-94 b folded, TESS](figures/Kepler-94_b_tess_fold.svg)

![Kepler-94 b folded, Kepler](figures/Kepler-94_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-94 b subtracted; 168,467 points over 1875.84 d, white noise 3700 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.56. Listed: 93.55493 d (3936 ppm, SNR 10.84, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.55493 d | 3936 | 2.91 | 10.84 | 2 | candidate (single event: one transit carries 80% of the SNR²) |
| 86.13242 d | 3909 | 2.72 | 10.01 | 2 | alias (single event: one transit carries 90% of the SNR²) |
| 92.15694 d | 2997 | 2.9 | 9.935 | 3 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 19, 2.9σ; another planet's transit or a gap's edge?)) |
| 88.79367 d | 2146 | 2.93 | 8.79 | 4 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 20, 4.9σ; another planet's transit or a gap's edge?)) |
| 99.54402 d | 2953 | 1.49 | 8.587 | 4 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 18, 4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (1814 and 4543 ppm): an eclipsing binary at 199.0880 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-94 b subtracted; 1,267,591 points over 1470.42 d, white noise 570.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.46564 d | 15.29 | 2.44 | 6.8 | 870 | alias (inconsistent depths: χ²/dof 1.2) |
| 22.96319 d | 80.01 | 1.4 | 6.575 | 49 | alias |
| 2.921873 d | 28.71 | 1.3 | 6.534 | 386 | alias (one transit deviates (epoch 298, 4.5σ; another planet's transit or a gap's edge?)) |
| 2.508112 d | 45.24 | 0.428 | 6.447 | 345 | residue (inconsistent depths: χ²/dof 1.4) |
| 0.8360445 d | 24.1 | 0.467 | 6.158 | 1024 | residue (inconsistent depths: χ²/dof 1.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-94 b subtracted; 1,436,658 points over 5605.67 d, white noise 580.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.41728 d | 133.6 | 1.98 | 6.737 | 14 | candidate |
| 40.18561 d | 99.2 | 1.17 | 6.023 | 30 | alias |
| 47.37256 d | 90.05 | 1.58 | 5.946 | 34 | candidate (one transit deviates (epoch 18, 4.4σ; another planet's transit or a gap's edge?)) |
| 41.33251 d | 53.46 | 3.71 | 5.767 | 37 | candidate |
| 66.39451 d | 65.59 | 3.54 | 5.515 | 22 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

