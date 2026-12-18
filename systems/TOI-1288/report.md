# TOI-1288

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 365733349 | 13 | 2 min | 204,953 | 2458711 to 2460636 |

## TOI-1288 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 105 | 104 | 1.54 | 0.04817 +0.00035 −0.00037 | 87.44 +0.62 −0.45 | 0.379 +0.055 −0.083 | 8.50 +0.26 −0.22 | 2.379 +0.010 −0.009 | 2320 +34 −35 | ok, 104 windows |

**All missions on one line:** 104 times over 5.3 yr; T0 2459751.793513 ± 0.000119, P 2.69983078 ± 4.5e-7 d; χ²ᵣ 1.296, scatter 1.873 min (median error 1.54 min). No flag.

No period stands out in the O − C.

Period change (not significant): 31.81 ± 60 ms/yr (ΔBIC 4.28).

![O − C of TOI-1288 b](figures/TOI-1288_b_oc.svg)

**Transits and velocities in one fit** (6 velocities: Gaia RVS, 6): the sets are too coarse for this planet: K < 1050 m/s, mass < 7.04 M Jup (95%), e held. The catalogue: K 20.89 m/s, 0.13875412 M Jup, e 0.

![TOI-1288 b folded, TESS](figures/TOI-1288_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1288 b subtracted; 204,020 points over 1924.64 d, white noise 989.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.078 d | 1135 | 1.79 | 9.888 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 19, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (1817 and 574 ppm): an eclipsing binary at 174.1560 d?) |
| 78.4195 d | 956.7 | 1.52 | 9.782 | 3 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 21, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 6.6σ (2106 and 584 ppm): an eclipsing binary at 156.8390 d?) |
| 83.51472 d | 1094 | 1.79 | 9.696 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 20, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.6σ (529 and 1818 ppm): an eclipsing binary at 167.0294 d?) |
| 88.07977 d | 1023 | 1.94 | 9.379 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 19, 4.4σ; another planet's transit or a gap's edge?)) |
| 82.34016 d | 942.9 | 1.29 | 8.77 | 3 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 20, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 4.7σ (350 and 1394 ppm): an eclipsing binary at 164.6803 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

