# Qatar-7

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 291685334 | 3 | 30 min, 2 min | 35,834 | 2458765 to 2460610 |

## Qatar-7 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | 34 | 2.3 | 0.10555 +0.00086 −0.00079 | 88.50 +0.98 −1.24 | 0.129 +0.101 −0.084 | 4.89 +0.05 −0.08 | 3.512 +0.021 −0.022 | 11141 +182 −165 | ok, 34 windows |

**All missions on one line:** 34 times over 5.0 yr; T0 2460000.159499 ± 0.000291, P 2.03202151 ± 1.1e-6 d; χ²ᵣ 0.861, scatter 6.009 min (median error 2.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): -7.778 ± 97.2 ms/yr (ΔBIC 3.52).

![O − C of Qatar-7 b](figures/Qatar-7_b_oc.svg)

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 3328 m/s, mass < 26.43 M Jup (95%), e held. The catalogue: K 239 m/s, 1.88 M Jup, e 0.

**Long baseline:** 38 times over 7.027 yr (literature 4, TESS 34): dP/dt -79.63 ± 46 ms/yr (ΔBIC 0.6351). No flag; Q′★ above 4.0e+3 (95%) if the planet raises the tide.

![All published times of Qatar-7 b](figures/Qatar-7_b_baseline.svg)

![Qatar-7 b folded, TESS](figures/Qatar-7_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Qatar-7 b subtracted; 35,674 points over 1845.6 d, white noise 4105 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 68.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.56971 d | 45400 | 2.32 | 75.7 | 4 | variability (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 720.2; odd/even depths differ by 45.1σ; odd/even depths differ by 46.2σ (69556 and 15670 ppm): an eclipsing binary at 33.1394 d?; odd/even transits offset by -10.3 min (10.7σ): an eccentric eclipsing binary at 33.1394 d?) |
| 43.06736 d | 24330 | 3.56 | 60.28 | 2 | variability (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 56.2σ; another planet's transit or a gap's edge?)) |
| 42.06579 d | 24330 | 3.56 | 60.28 | 2 | variability (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 56.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 71.5σ; odd/even depths differ by 72.2σ (1606 and 62179 ppm): an eclipsing binary at 84.1316 d?) |
| 39.32237 d | 24330 | 3.56 | 60.28 | 2 | variability (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 56.2σ; another planet's transit or a gap's edge?)) |
| 37.68394 d | 23900 | 3.56 | 59.74 | 3 | variability (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 56.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 22.7σ (651 and 24352 ppm): an eclipsing binary at 75.3679 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
