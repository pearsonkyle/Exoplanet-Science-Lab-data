# TOI-1823

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 142381532 | 9 | 2 min | 146,310 | 2458683 to 2460395 |

## TOI-1823 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 6 | 1.01 | 0.08583 +0.00051 −0.00048 | 89.89 +0.08 −0.09 | 0.105 +0.084 −0.072 | 54.29 +0.37 −0.63 | 5.898 +0.024 −0.024 | 7367 +88 −83 | ok, 6 windows |

**All missions on one line:** 6 times over 4.6 yr; T0 2459491.450573 ± 0.000285, P 38.81359622 ± 1.7e-5 d; χ²ᵣ 0.5024, scatter 0.8129 min (median error 1.01 min). No flag.

![O − C of TOI-1823 b](figures/TOI-1823_b_oc.svg)

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 389.3 m/s, mass < 5.727 M Jup (95%), e held. The catalogue: K 14.4 m/s, 0.21206412 M Jup, e 0.

![TOI-1823 b folded, TESS](figures/TOI-1823_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1823 b subtracted; 145,735 points over 1711.39 d, white noise 1076 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.85625 d | 570.9 | 5.33 | 8.666 | 3 | residue (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 5, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (812 and 281 ppm): an eclipsing binary at 73.7125 d?) |
| 61.42708 d | 571.9 | 5.33 | 8.657 | 3 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 3, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (812 and 281 ppm): an eclipsing binary at 122.8542 d?) |
| 92.14086 d | 593.5 | 4.91 | 8.643 | 3 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 2, 3.1σ; another planet's transit or a gap's edge?)) |
| 64.08016 d | 644.3 | 4.14 | 8.561 | 3 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 3, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (1024 and 389 ppm): an eclipsing binary at 128.1603 d?) |
| 63.25776 d | 481.4 | 5.79 | 8.529 | 3 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 3, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

