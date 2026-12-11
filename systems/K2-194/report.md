# K2-194

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 706595 | 1 | 2 min | 11,343 | 2460775 to 2460799 |
| K2 | ktwo212672300 | 2 | 29 min, 59 s | 99,575 | 2457217 to 2458247 |

## K2-194 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.71) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 2 | 7.83 | 0.63690 +0.13548 −0.54861 | 86.74 +1.11 −0.29 | 1.626 +0.115 −0.602 | 27.98 +0.96 −0.91 | 4.019 +0.307 −0.311 | 405637 +190930 −397843 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.71; 7.1 and above the same search at other phases are needed).

K2 fit: per sits at the edge of its prior.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** 2 times: too few for a line.

![K2-194 b folded, K2](figures/K2-194_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-194 b subtracted; 11,266 points over 23.7109 d, white noise 4660 ppm; periods 0.5 to 10.52 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.09065 d | 1483 | 1.23 | 4.845 | 8 | candidate |
| 0.5207938 d | 1202 | 0.49 | 4.805 | 30 | candidate |
| 9.726188 d | 3018 | 1.11 | 4.682 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 0.6369903 d | 1345 | 0.455 | 4.624 | 24 | candidate |
| 0.7807717 d | 1858 | 0.28 | 4.582 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-194 b subtracted; 99,137 points over 1029.09 d, white noise 313.8 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 7.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.704 d | 775.9 | 6.72 | 20.67 | 2 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (656 and 967 ppm): an eclipsing binary at 177.4080 d?) |
| 81.312 d | 775.2 | 6.72 | 20.67 | 2 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?)) |
| 40.85517 d | 611.3 | 6.19 | 20.34 | 4 | residue (one transit deviates (epoch 1, -6.5σ; another planet's transit or a gap's edge?)) |
| 93.32496 d | 647.7 | 7.98 | 18.95 | 2 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?)) |
| 21.21114 d | 330.9 | 6.77 | 15.89 | 7 | alias (inconsistent depths: χ²/dof 48.4; odd/even depths differ by 14.2σ; odd/even depths differ by 13.6σ (-2 and 572 ppm): an eclipsing binary at 42.4223 d?) |

![Periodogram, K2](figures/residual_k2.svg)

