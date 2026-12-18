# Qatar-8

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 103751498 | 8 | 30 min, 2 min | 83,809 | 2458683 to 2460340 |

## Qatar-8 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 49 | 47 | 0.984 | 0.10000 +0.00042 −0.00037 | 89.12 +0.60 −0.65 | 0.122 +0.087 −0.082 | 7.89 +0.05 −0.11 | 3.946 +0.012 −0.011 | 10000 +84 −74 | ok, 47 windows |

**All missions on one line:** 47 times over 4.5 yr; T0 2459607.546627 ± 0.000128, P 3.71464942 ± 1.1e-6 d; χ²ᵣ 1.458, scatter 1.972 min (median error 0.984 min). No flag.

No period stands out in the O − C.

Period change (not significant): 180.8 ± 119 ms/yr (ΔBIC 0.5024).

![O − C of Qatar-8 b](figures/Qatar-8_b_oc.svg)

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 825.8 m/s, mass < 6.586 M Jup (95%), e held. The catalogue: K 47.7 m/s, 0.371 M Jup, e 0.

![Qatar-8 b folded, TESS](figures/Qatar-8_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Qatar-8 b subtracted; 83,406 points over 1656.15 d, white noise 1544 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.67717 d | 1037 | 5.81 | 8.965 | 3 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 7, -2.8σ; another planet's transit or a gap's edge?)) |
| 98.12267 d | 1134 | 5.36 | 8.828 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 53.50399 d | 829.4 | 11.4 | 8.796 | 4 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 23, 4.0σ; another planet's transit or a gap's edge?)) |
| 80.29721 d | 1061 | 4.93 | 8.359 | 2 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 15, 2.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.6σ (1594 and 665 ppm): an eclipsing binary at 160.5944 d?) |
| 87.05819 d | 1018 | 5.81 | 8.294 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 14, 2.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

