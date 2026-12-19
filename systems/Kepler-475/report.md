# Kepler-475

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121108727 | 9 | 30 min, 2 min | 143,982 | 2458683 to 2460533 |
| Kepler | kplr005084942 | 40 | 29 min, 59 s | 1,519,007 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 5.528 ppt. ZTF r: no period in 1 seasons, rms beyond its errors 5.035 mmag (an upper bound).

## Kepler-475 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 72 | not recovered (fold SNR 5.61) | — | — | — | — | — | — | — | not run |
| Kepler | 405 | 401 | 2.67 | 0.02928 +0.00034 −0.00034 | 86.34 +0.27 −0.27 | 0.679 +0.026 −0.030 | 10.64 +0.35 −0.35 | 1.731 +0.013 −0.011 | 857 +20 −20 | ok, 101 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.61; 7.1 and above the same search at other phases are needed).

Kepler fit: 101 of 401 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 401 times over 4.0 yr; T0 2455652.527858 ± 0.000096, P 3.10550674 ± 8.2e-7 d; χ²ᵣ 1.258, scatter 3.729 min (median error 2.67 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -130.8 ± 149 ms/yr (ΔBIC 5.031).

![O − C of Kepler-475 b](figures/Kepler-475_b_oc.svg)

**Transits and velocities in one fit** (49 velocities: Gaia RVS, 49): the sets are too coarse for this planet: K < 7614 m/s, mass < 52.32 M Jup (95%), e held.

![Kepler-475 b folded, Kepler](figures/Kepler-475_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-475 b subtracted; 143,367 points over 1849.77 d, white noise 5900 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.75262 d | 3312 | 5.19 | 9.366 | 2 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 26, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (1923 and 4770 ppm): an eclipsing binary at 135.5052 d?) |
| 97.97033 d | 3374 | 5.19 | 9.072 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 7, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (1712 and 4770 ppm): an eclipsing binary at 195.9407 d?) |
| 93.15985 d | 3146 | 5.19 | 9.01 | 3 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 19, 3.2σ; another planet's transit or a gap's edge?)) |
| 63.39302 d | 3295 | 5.15 | 8.93 | 3 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 28, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (1591 and 4781 ppm): an eclipsing binary at 126.7860 d?) |
| 99.40812 d | 3648 | 3.71 | 8.685 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 18, 2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (2053 and 5316 ppm): an eclipsing binary at 198.8162 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-475 b subtracted; 1,514,797 points over 1459.45 d, white noise 637.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.22068 d | 194.5 | 1.43 | 6.909 | 13 | alias (one transit deviates (epoch 12, 4.1σ; another planet's transit or a gap's edge?)) |
| 2.635512 d | 19.42 | 2.78 | 6.01 | 475 | alias |
| 0.8750414 d | 24.66 | 0.568 | 5.91 | 1180 | alias |
| 1.977305 d | 41.21 | 0.403 | 5.569 | 522 | alias |
| 1.573177 d | 24.28 | 0.878 | 5.403 | 658 | alias (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-475 b subtracted; 1,658,945 points over 5568.63 d, white noise 650.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.45222 d | 154.6 | 1.75 | 7.518 | 19 | candidate |
| 89.21933 d | 147.8 | 2.25 | 7.195 | 18 | alias (one transit deviates (epoch 12, 5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 90.07272 d | 112.3 | 3.34 | 6.832 | 14 | alias |
| 48.28344 d | 65.3 | 4.32 | 6.708 | 31 | alias |
| 42.95544 d | 61.82 | 4.14 | 6.244 | 33 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

