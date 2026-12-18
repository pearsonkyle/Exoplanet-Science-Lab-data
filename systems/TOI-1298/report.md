# TOI-1298

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237104103 | 42 | 30 min, 2 min | 503,903 | 2458683 to 2460663 |

## TOI-1298 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 202 | 201 | 2.46 | 0.06085 +0.00042 −0.00050 | 87.94 +0.88 −0.55 | 0.314 +0.073 −0.129 | 8.73 +0.29 −0.24 | 4.034 +0.018 −0.018 | 3703 +51 −61 | ok, 101 windows |

TESS fit: 101 of 201 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 201 times over 5.4 yr; T0 2459764.419403 ± 0.000119, P 4.53714287 ± 9.0e-7 d; χ²ᵣ 0.9035, scatter 2.861 min (median error 2.46 min). No flag.

No period stands out in the O − C.

Period change (not significant): -88.08 ± 103 ms/yr (ΔBIC 4.576).

![O − C of TOI-1298 b](figures/TOI-1298_b_oc.svg)

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 574.4 m/s, mass < 5.278 M Jup (95%), e held. The catalogue: K 33.6 m/s, 0.31148883 M Jup, e 0.

![TOI-1298 b folded, TESS](figures/TOI-1298_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1298 b subtracted; 501,403 points over 1979.4 d, white noise 1653 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.89991 d | 509.9 | 2.57 | 7.67 | 12 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 15, 11.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.4σ (1109 and 216 ppm): an eclipsing binary at 143.7998 d?) |
| 57.75642 d | 594.9 | 1.82 | 7.186 | 11 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 19, 11.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (1101 and 210 ppm): an eclipsing binary at 115.5128 d?) |
| 43.21775 d | 337.6 | 3.04 | 7.071 | 21 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 25, 11.3σ; another planet's transit or a gap's edge?)) |
| 46.37903 d | 396.4 | 2.41 | 6.997 | 18 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 23, 12.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 100.0147 d | 605.8 | 1.78 | 6.518 | 9 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 11, 11.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (922 and 227 ppm): an eclipsing binary at 200.0295 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

