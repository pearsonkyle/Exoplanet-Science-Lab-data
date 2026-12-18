# TIC 147027702

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 147027702 | 7 | 30 min, 10 min, 3 min, 2 min | 56,885 | 2458544 to 2461099 |

## TIC 147027702 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 4 | 7.56 | 0.04560 +0.00065 −0.00064 | 89.61 +0.27 −0.27 | 0.204 +0.131 −0.140 | 27.75 +0.57 −0.96 | 13.617 +0.115 −0.108 | 2080 +59 −58 | ok, 4 windows |

**All missions on one line:** 4 times over 6.9 yr; T0 2460060.503840 ± 0.001920, P 44.40500287 ± 8.6e-5 d; χ²ᵣ 0.2626, scatter 1.908 min (median error 7.56 min). No flag.

![O − C of TIC 147027702 b](figures/TIC_147027702_b_oc.svg)

**Transits and velocities in one fit** (69 velocities: Gaia RVS, 69): the sets are too coarse for this planet: K < 428.2 m/s, mass < 9.505 M Jup (95%), e held. The catalogue: K 50.43 m/s, 1.09 M Jup, e 0.127.

![TIC 147027702 b folded, TESS](figures/TIC_147027702_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 147027702 b subtracted; 56,619 points over 2554.19 d, white noise 1143 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.6176 d | 939.2 | 13.8 | 14.63 | 3 | unstable (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 45, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 6.2σ (1602 and 678 ppm): an eclipsing binary at 111.2352 d?) |
| 70.44225 d | 1058 | 10.8 | 14.38 | 2 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 35, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 5.4σ (1606 and 753 ppm): an eclipsing binary at 140.8845 d?) |
| 88.05281 d | 1058 | 10.8 | 14.37 | 2 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 28, 3.3σ; another planet's transit or a gap's edge?)) |
| 35.22171 d | 1039 | 8.17 | 13.9 | 3 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 71, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.8σ (1206 and 525 ppm): an eclipsing binary at 70.4434 d?) |
| 41.05261 d | 1683 | 22.9 | 13.56 | 2 | residue (single event: one transit carries 96% of the SNR²; odd/even depths differ by 5.9σ (1729 and 599 ppm): an eclipsing binary at 82.1052 d?; odd/even transits offset by 383.5 min (3.1σ): an eccentric eclipsing binary at 82.1052 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

