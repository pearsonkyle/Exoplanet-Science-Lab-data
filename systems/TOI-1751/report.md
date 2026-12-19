# TOI-1751

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 287080092 | 39 | 2 min, 30 min | 593,168 | 2458711 to 2460663 |

## TOI-1751 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | 23 | 8.23 | — | — | — | — | — | — | no posterior, 23 windows |

TESS fit: The sampler stopped (time limit reached) with 1.1 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 23 times over 5.2 yr; T0 2459782.751668 ± 0.001110, P 37.46844181 ± 6.1e-5 d; χ²ᵣ 0.8698, scatter 8.399 min (median error 8.23 min). No flag.

No period stands out in the O − C.

Period change (not significant): -5660 ± 7400 ms/yr (ΔBIC 2.55).

![O − C of TOI-1751 b](figures/TOI-1751_b_oc.svg)

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1751 b subtracted; 590,379 points over 1951.42 d, white noise 556.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.67819 d | 163.5 | 3.95 | 7.191 | 9 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 25.8) |
| 99.30754 d | 112.8 | 8.17 | 6.958 | 8 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 17, 8.9σ; another planet's transit or a gap's edge?)) |
| 76.52356 d | 99.3 | 6.9 | 6.104 | 10 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 22, 8.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 7.1σ (44 and 336 ppm): an eclipsing binary at 153.0471 d?) |
| 95.31731 d | 102 | 5.58 | 5.963 | 10 | alias (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 14.7; odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (16 and 185 ppm): an eclipsing binary at 190.6346 d?) |
| 73.37118 d | 108.8 | 4.36 | 5.574 | 11 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 23, 8.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

