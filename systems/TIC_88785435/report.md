# TIC 88785435

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 88785435 | 3 | 30 min, 10 min, 3 min | 13,670 | 2458600 to 2460094 |

## TIC 88785435 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 7.81 | 0.05684 +0.00173 −0.00173 | 88.40 +0.23 −0.20 | 0.569 +0.051 −0.070 | 19.50 +0.78 −0.64 | 3.849 +0.097 −0.100 | 3230 +200 −193 | ok, 6 windows |

**All missions on one line:** 6 times over 4.1 yr; T0 2459649.610423 ± 0.004110, P 10.50864336 ± 7.8e-5 d; χ²ᵣ 4.613, scatter 22.61 min (median error 7.81 min). No flag.

![O − C of TIC 88785435 b](figures/TIC_88785435_b_oc.svg)

**Transits and velocities in one fit** (47 velocities: Gaia RVS, 47): the sets are too coarse for this planet: K < 2716 m/s, mass < 23.94 M Jup (95%), e held.

![TIC 88785435 b folded, TESS](figures/TIC_88785435_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 88785435 b subtracted; 13,586 points over 1493.5 d, white noise 1350 ppm; periods 0.5 to 48.042 d; the periodogram's noise floor is SNR 7.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.64282 d | 8554 | 4.93 | 18.4 | 2 | untested (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 9.0σ (12101 and 3930 ppm): an eclipsing binary at 95.2856 d?) |
| 44.75538 d | 8554 | 4.93 | 18.4 | 2 | untested (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 9.0σ (12100 and 3925 ppm): an eclipsing binary at 89.5108 d?) |
| 42.19793 d | 8554 | 4.93 | 18.4 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 9.0σ (12099 and 3926 ppm): an eclipsing binary at 84.3959 d?) |
| 39.91696 d | 8554 | 4.93 | 18.4 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 9.0σ (12098 and 3927 ppm): an eclipsing binary at 79.8339 d?) |
| 37.86993 d | 8554 | 4.93 | 18.4 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 9.0σ (12097 and 3928 ppm): an eclipsing binary at 75.7399 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
