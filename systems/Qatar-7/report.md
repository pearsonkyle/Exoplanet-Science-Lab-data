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

**TESS:** Qatar-7 b subtracted; 35,663 points over 1845.6 d, white noise 4106 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 66.5. Listed: 33.59853 d (22450 ppm, SNR 58.7, 2 transits); 34.23247 d (22450 ppm, SNR 58.65, 2 transits); 42.33323 d (24290 ppm, SNR 58.36, 2 transits); 41.37111 d (24290 ppm, SNR 58.36, 2 transits); 37.92351 d (24290 ppm, SNR 58.36, 2 transits); 29.84145 d (24290 ppm, SNR 58.36, 2 transits); 27.58074 d (24290 ppm, SNR 58.36, 2 transits); 25.63843 d (24290 ppm, SNR 58.36, 2 transits); 16.56975 d (34690 ppm, SNR 54.77, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.59853 d | 22450 | 4.22 | 58.7 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 55.8σ; another planet's transit or a gap's edge?)) |
| 34.23247 d | 22450 | 4.22 | 58.65 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 56.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 70.9σ; odd/even depths differ by 72.1σ (1471 and 59266 ppm): an eclipsing binary at 68.4649 d?) |
| 42.33323 d | 24290 | 3.56 | 58.36 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 54.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 69.4σ; odd/even depths differ by 70.1σ (1555 and 62182 ppm): an eclipsing binary at 84.6665 d?) |
| 41.37111 d | 24290 | 3.56 | 58.36 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 54.6σ; another planet's transit or a gap's edge?)) |
| 37.92351 d | 24290 | 3.56 | 58.36 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 54.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

