# TOI-1772

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 85293053 | 2 | 2 min | 32,854 | 2458870 to 2459636 |

## TOI-1772.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 6.91 | 0.02529 +0.00080 −0.00077 | 89.01 +0.60 −0.49 | 0.307 +0.137 −0.183 | 17.91 +0.67 −0.89 | 3.356 +0.082 −0.078 | 639 +41 −38 | ok, 7 windows |

**All missions on one line:** 7 times over 2.1 yr; T0 2459153.650186 ± 0.002680, P 8.05422001 ± 6.1e-5 d; χ²ᵣ 2.861, scatter 9.727 min (median error 6.91 min). No flag.

![O − C of TOI-1772.01](figures/TOI-1772.01_oc.svg)

**Transits and velocities in one fit** (18 velocities: Gaia RVS, 18): the sets are too coarse for this planet: K < 407.6 m/s, mass < 4.084 M Jup (95%), e held.

![TOI-1772.01 folded, TESS](figures/TOI-1772.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1772.01 subtracted; 32,744 points over 765.513 d, white noise 755.9 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 12.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.394766 d | 957.6 | 5.11 | 26.21 | 4 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 79, 34.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 39.6σ; odd/even depths differ by 39.6σ (3465 and 122 ppm): an eclipsing binary at 18.7895 d?) |
| 10.79696 d | 934.3 | 5.34 | 26.11 | 4 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 69, 34.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 40.1σ; odd/even depths differ by 40.1σ (3402 and 105 ppm): an eclipsing binary at 21.5939 d?) |
| 9.296067 d | 905.7 | 5.52 | 26.05 | 4 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 80, 34.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.1σ; odd/even depths differ by 13.0σ (131 and 1174 ppm): an eclipsing binary at 18.5921 d?) |
| 8.828413 d | 822.4 | 5.42 | 24.4 | 5 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 84, 36.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.4σ; odd/even depths differ by 16.6σ (12 and 1194 ppm): an eclipsing binary at 17.6568 d?) |
| 7.266403 d | 706.2 | 5.09 | 21.66 | 5 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 102, 37.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.7σ; odd/even depths differ by 10.1σ (61 and 886 ppm): an eclipsing binary at 14.5328 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

