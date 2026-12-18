# Qatar-4

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 440113053 | 3 | 30 min, 2 min | 35,627 | 2458765 to 2460610 |

## Qatar-4 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | 37 | 1.37 | 0.13808 +0.00132 −0.00130 | 88.61 +0.88 −0.87 | 0.182 +0.106 −0.114 | 7.49 +0.11 −0.18 | 2.075 +0.017 −0.014 | 19065 +367 −357 | ok, 37 windows |

**All missions on one line:** 37 times over 5.0 yr; T0 2460093.070408 ± 0.000164, P 1.80536441 ± 5.2e-7 d; χ²ᵣ 0.9052, scatter 1.7 min (median error 1.37 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5.711 ± 50.3 ms/yr (ΔBIC 3.598).

![O − C of Qatar-4 b](figures/Qatar-4_b_oc.svg)

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 3057 m/s, mass < 17.16 M Jup (95%), e held. The catalogue: K 1087 m/s, 6.1 M Jup, e 0.

**Long baseline:** 52 times over 8.996 yr (literature 15, TESS 37): dP/dt -17.46 ± 17.4 ms/yr (ΔBIC 2.943). No flag; Q′★ above 8.1e+3 (95%) if the planet raises the tide.

![All published times of Qatar-4 b](figures/Qatar-4_b_baseline.svg)

![Qatar-4 b folded, TESS](figures/Qatar-4_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Qatar-4 b subtracted; 35,444 points over 1845.6 d, white noise 5163 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 9.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.41097 d | 12840 | 1.75 | 17.75 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 11.3σ; another planet's transit or a gap's edge?)) |
| 39.61049 d | 12840 | 1.75 | 17.75 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 11.3σ; another planet's transit or a gap's edge?)) |
| 32.53719 d | 12840 | 1.75 | 17.75 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 11.3σ; another planet's transit or a gap's edge?)) |
| 35.72711 d | 12830 | 1.75 | 17.75 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.2σ; odd/even depths differ by 13.5σ (7002 and 29104 ppm): an eclipsing binary at 71.4542 d?) |
| 44.44104 d | 12830 | 1.75 | 17.75 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.2σ; odd/even depths differ by 13.5σ (7002 and 29097 ppm): an eclipsing binary at 88.8821 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

