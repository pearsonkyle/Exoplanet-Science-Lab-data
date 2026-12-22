# TOI-791

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 306472057 | 44 | 30 min, 2 min | 660,183 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 44 sectors; 5-95 % range 1.575 ppt. ZTF: none (south of its sky, or too bright).

## TOI-791 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 2.81 | 0.06905 +0.00053 −0.00054 | 89.68 +0.05 −0.05 | 0.465 +0.051 −0.061 | 83.21 +2.61 −2.54 | 12.316 +0.070 −0.073 | 4768 +73 −74 | ok, 5 windows |

**All missions on one line:** 5 times over 4.6 yr; T0 2459124.147274 ± 0.003290, P 139.30444671 ± 7.6e-4 d; χ²ᵣ 14.51, scatter 8.434 min (median error 2.81 min). Flags: excess scatter.

![O − C of TOI-791 b](figures/TOI-791_b_oc.svg)

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 1203 m/s, mass < 37.96 M Jup (95%), e held.

![TOI-791 b folded, TESS](figures/TOI-791_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-791 b, TOI-791 c subtracted; 657,451 points over 2720.49 d, white noise 1455 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.74569 d | 1244 | 9.73 | 14.94 | 5 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 17.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.0σ; odd/even depths differ by 12.4σ (68 and 2079 ppm): an eclipsing binary at 191.4914 d?) |
| 74.33202 d | 425.9 | 10.4 | 10.42 | 13 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 24, 23.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (230 and 513 ppm): an eclipsing binary at 148.6640 d?) |
| 85.96819 d | 565.5 | 10.2 | 10.25 | 8 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 20, 22.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.1σ; odd/even depths differ by 14.5σ (125 and 1950 ppm): an eclipsing binary at 171.9364 d?) |
| 61.86415 d | 391.8 | 8.33 | 10.04 | 19 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 40.5) |
| 99.85608 d | 467.8 | 9.84 | 9.996 | 11 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 18, 22.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.3σ (113 and 797 ppm): an eclipsing binary at 199.7122 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

