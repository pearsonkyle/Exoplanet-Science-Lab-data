# TOI-797

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271596225 | 43 | 2 min | 697,499 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 12.47 d in 1 of 43 sectors (not reliable); over 10 d on a star of V 13.7: PDC may have taken part of it out; 5-95 % range 2.535 ppt. ZTF: none (south of its sky, or too bright).

## TOI-797 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 538 | folded (SNR 27.7) | — | 0.02407 +0.00064 −0.00077 | 86.98 +0.61 −0.47 | 0.530 +0.061 −0.086 | 10.08 +0.48 −0.42 | 1.201 +0.026 −0.027 | 579 +31 −36 | ok, 269 windows |

TESS: too shallow to time transit by transit; all 661 transits folded at one period: T0 2459686.42039 ± 0.00105, P 1.8007949 ± 0.00000242 d, 590 ppm in the fold.

TESS fit: 269 of 537 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 1578 m/s, mass < 5.821 M Jup (95%), e held.

![TOI-797 b folded, TESS](figures/TOI-797_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-797 b, TOI-797.02, TOI-797.03 subtracted; 694,669 points over 2720.53 d, white noise 2587 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.38939 d | 819.4 | 1.99 | 7.077 | 11 | alias (inconsistent depths: χ²/dof 19.2; odd/even depths differ by 7.9σ; odd/even depths differ by 7.8σ (1691 and -107 ppm): an eclipsing binary at 190.7788 d?) |
| 47.69645 d | 488.6 | 2.57 | 6.551 | 20 | alias (inconsistent depths: χ²/dof 8.8; odd/even depths differ by 3.0σ (240 and 697 ppm): an eclipsing binary at 95.3929 d?) |
| 79.01412 d | 606.5 | 2.37 | 6.525 | 14 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 11, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.3σ (927 and 319 ppm): an eclipsing binary at 158.0282 d?) |
| 80.60976 d | 865.3 | 1.73 | 5.818 | 8 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 1, 8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.7σ (1467 and 382 ppm): an eclipsing binary at 161.2195 d?) |
| 44.38092 d | 446.4 | 2.31 | 5.791 | 21 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 2, 8.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

