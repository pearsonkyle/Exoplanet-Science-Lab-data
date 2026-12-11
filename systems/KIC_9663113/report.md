# KIC 9663113

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009663113 | 21 | 29 min, 59 s | 514,456 | 2454965 to 2456424 |

## KIC 9663113 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1 | 1 | 5.42 | 0.04111 +0.00064 −0.00061 | 89.70 +0.03 −0.03 | 0.711 +0.038 −0.045 | 136.78 +7.95 −7.29 | 24.311 +0.319 −0.302 | 1690 +53 −49 | ok, 1 window |

**Timing:** no transit could be timed one by one.

![KIC 9663113 b folded, Kepler](figures/KIC_9663113_b_kepler_fold.svg)

## Kepler-458 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 48 | 47 | 6.29 | 0.02949 +0.00034 −0.00022 | 89.11 +0.58 −0.58 | 0.237 +0.138 −0.153 | 15.38 +0.37 −0.69 | 10.341 +0.043 −0.042 | 869 +20 −13 | ok, 47 windows |

Kepler fit: Short cadence binned to 300 s in 15 windows (the model integrates over the longer exposure).

**All missions on one line:** 47 times over 3.9 yr; T0 2455618.749581 ± 0.000602, P 20.74027704 ± 3.1e-5 d; χ²ᵣ 1.083, scatter 7.36 min (median error 6.29 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1575 ± 5230 ms/yr (ΔBIC 3.752).

![O − C of Kepler-458 c](figures/Kepler-458_c_oc.svg)

![Kepler-458 c folded, Kepler](figures/Kepler-458_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-458 c, KIC 9663113 b subtracted; 513,178 points over 1459.45 d, white noise 183.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.56047 d | 55.54 | 14.3 | 6.866 | 21 | alias (inconsistent depths: χ²/dof 4.3; odd/even depths differ by 3.8σ; odd/even depths differ by 3.6σ (85 and 27 ppm): an eclipsing binary at 99.1209 d?) |
| 99.04667 d | 70.06 | 11.9 | 5.696 | 11 | candidate (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 7.4) |
| 13.83325 d | 24.72 | 12.3 | 5.23 | 73 | residue |
| 19.53581 d | 27.35 | 12.2 | 4.925 | 51 | alias (one transit deviates (epoch 18, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.6σ (9 and 49 ppm): an eclipsing binary at 39.0716 d?) |
| 77.16811 d | 57.85 | 10.9 | 4.616 | 12 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 3, 5.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

