# TOI-1722

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 85242435 | 4 | 2 min | 58,583 | 2458843 to 2460340 |

## TOI-1722 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 2.57 | 0.03872 +0.00047 −0.00047 | 89.16 +0.48 −0.44 | 0.271 +0.125 −0.153 | 18.54 +0.54 −0.83 | 3.972 +0.031 −0.027 | 1499 +36 −37 | ok, 8 windows |

**All missions on one line:** 8 times over 4.0 yr; T0 2459362.796221 ± 0.000735, P 9.60526371 ± 1.2e-5 d; χ²ᵣ 1.953, scatter 3.743 min (median error 2.57 min). No flag.

Period change (not significant): -699.2 ± 2700 ms/yr (ΔBIC 1.949).

![O − C of TOI-1722 b](figures/TOI-1722_b_oc.svg)

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 339.1 m/s, mass < 3.953 M Jup (95%), e held.

![TOI-1722 b folded, TESS](figures/TOI-1722_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1722 b subtracted; 58,305 points over 1497.02 d, white noise 801.8 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 6.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.83021 d | 1213 | 6.03 | 13.31 | 2 | threshold (single event: one transit carries 79% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.6σ (1474 and 830 ppm): an eclipsing binary at 95.6604 d?) |
| 42.20313 d | 1213 | 6.03 | 13.31 | 2 | alias (single event: one transit carries 79% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.6σ (1474 and 830 ppm): an eclipsing binary at 84.4063 d?) |
| 37.76069 d | 1213 | 6.03 | 13.31 | 2 | alias (single event: one transit carries 79% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.6σ (1474 and 830 ppm): an eclipsing binary at 75.5214 d?) |
| 34.45307 d | 938.9 | 6.03 | 10.98 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.3σ (1474 and 400 ppm): an eclipsing binary at 68.9061 d?) |
| 31.45715 d | 938.9 | 6.03 | 10.98 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.3σ (1474 and 400 ppm): an eclipsing binary at 62.9143 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

