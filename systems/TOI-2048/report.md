# TOI-2048

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159873822 | 7 | 2 min | 93,145 | 2458739 to 2460452 |

## TOI-2048 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 8 | 12.4 | 0.03669 +0.00096 −0.00115 | 89.75 +0.17 −0.24 | 0.129 +0.119 −0.088 | 29.83 +0.83 −0.95 | 3.609 +0.119 −0.100 | 1347 +71 −83 | ok, 8 windows |

**All missions on one line:** 8 times over 4.6 yr; T0 2459097.643321 ± 0.023700, P 13.79086921 ± 5.7e-4 d; χ²ᵣ 127.5, scatter 87.31 min (median error 12.4 min). Flags: excess scatter.

Period change (not significant): -104000 ± 102000 ms/yr (ΔBIC -129.9).

![O − C of TOI-2048 b](figures/TOI-2048_b_oc.svg)

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 477.3 m/s, mass < 4.794 M Jup (95%), e held.

![TOI-2048 b folded, TESS](figures/TOI-2048_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2048 b subtracted; 92,669 points over 1713.63 d, white noise 1602 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 6.73. Listed: 85.80081 d (3314 ppm, SNR 13.29, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.15723 d | 3125 | 4.46 | 14.02 | 3 | residue (single event: one transit carries 66% of the SNR²) |
| 85.80081 d | 3314 | 4.12 | 13.29 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 64.35003 d | 2533 | 4.12 | 12.72 | 3 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 3, -4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.0σ (1225 and 3308 ppm): an eclipsing binary at 128.7001 d?) |
| 55.85652 d | 3047 | 4.47 | 12.36 | 2 | alias (single event: one transit carries 83% of the SNR²) |
| 71.81553 d | 3047 | 4.47 | 12.36 | 2 | alias (single event: one transit carries 83% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

