# HATS-52

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 19684256 | 6 | 30 min, 2 min | 64,796 | 2458517 to 2461072 |

## HATS-52 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 94 | 93 | 1.65 | 0.14143 +0.00124 −0.00142 | 86.04 +1.08 −0.73 | 0.375 +0.057 −0.095 | 5.43 +0.16 −0.13 | 2.094 +0.015 −0.016 | 20002 +351 −399 | ok, 93 windows |

**All missions on one line:** 93 times over 7.0 yr; T0 2460045.006549 ± 0.000127, P 1.36665643 ± 2.1e-7 d; χ²ᵣ 0.9753, scatter 2.098 min (median error 1.65 min). No flag.

No period stands out in the O − C.

Period change (not significant): -10.48 ± 18.4 ms/yr (ΔBIC 4.207).

![O − C of HATS-52 b](figures/HATS-52_b_oc.svg)

![HATS-52 b folded, TESS](figures/HATS-52_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-52 b subtracted; 64,499 points over 2554.19 d, white noise 6559 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 10.9. Listed: 59.67731 d (12680 ppm, SNR 23.68, 3 transits); 78.52277 d (12660 ppm, SNR 23.64, 2 transits); 71.90579 d (12580 ppm, SNR 22.99, 2 transits); 58.65998 d (12580 ppm, SNR 22.99, 2 transits); 55.72699 d (12580 ppm, SNR 22.98, 2 transits); 69.65873 d (12570 ppm, SNR 22.98, 2 transits); 65.56116 d (12570 ppm, SNR 22.98, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.67731 d | 12680 | 3.7 | 23.68 | 3 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 14.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.6σ; odd/even depths differ by 19.4σ (2890 and 23691 ppm): an eclipsing binary at 119.3546 d?) |
| 78.52277 d | 12660 | 3.7 | 23.64 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 14.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.6σ; odd/even depths differ by 19.4σ (2889 and 23692 ppm): an eclipsing binary at 157.0455 d?) |
| 71.90579 d | 12580 | 3.7 | 22.99 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 14.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.2σ; odd/even depths differ by 20.0σ (1783 and 23703 ppm): an eclipsing binary at 143.8116 d?) |
| 58.65998 d | 12580 | 3.7 | 22.99 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 14.3σ; another planet's transit or a gap's edge?)) |
| 85.73382 d | 12580 | 3.7 | 22.98 | 2 | untested (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 14.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

