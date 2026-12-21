# TOI-715

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271971130 | 43 | 2 min | 699,379 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 43 sectors; 5-95 % range 7.902 ppt. ZTF: none (south of its sky, or too bright).

## TOI-715 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | folded (SNR 25.1) | — | 0.06596 +0.00159 −0.00162 | 89.85 +0.10 −0.11 | 0.199 +0.134 −0.133 | 76.05 +1.90 −2.71 | 2.022 +0.040 −0.034 | 4350 +212 −211 | ok, 55 windows |

TESS: too shallow to time transit by transit; all 68 transits folded at one period: T0 2459677.70936 ± 0.00172, P 19.2879492 ± 0.0000422 d, 4360 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![TOI-715 b folded, TESS](figures/TOI-715_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-715 b subtracted; 696,439 points over 2720.53 d, white noise 8964 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.32569 d | 4545 | 0.433 | 6.095 | 14 | candidate |
| 92.33436 d | 4637 | 0.567 | 6.006 | 10 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 28, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (2764 and 8290 ppm): an eclipsing binary at 184.6687 d?) |
| 76.11378 d | 3512 | 0.7 | 5.868 | 14 | candidate |
| 79.25748 d | 2397 | 1.54 | 5.826 | 13 | candidate |
| 44.8319 d | 1761 | 1.4 | 5.165 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

