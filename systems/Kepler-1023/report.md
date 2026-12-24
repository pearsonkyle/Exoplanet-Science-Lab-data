# Kepler-1023

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299154193 | 5 | 2 min | 80,857 | 2460313 to 2460559 |
| Kepler | kplr011656918 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1023 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | 18 | 9.85 | 0.03060 +0.00075 −0.00084 | 89.38 +0.09 −0.08 | 0.783 +0.037 −0.054 | 72.86 +6.99 −5.51 | 4.368 +0.108 −0.103 | 937 +46 −51 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 18 times over 3.9 yr; T0 2455677.674153 ± 0.001460, P 62.13869475 ± 2.0e-4 d; χ²ᵣ 0.7324, scatter 10.63 min (median error 9.85 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5426 ± 39500 ms/yr (ΔBIC 2.872).

![O − C of Kepler-1023 b](figures/Kepler-1023_b_oc.svg)

![Kepler-1023 b folded, Kepler](figures/Kepler-1023_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1023 b subtracted; 80,398 points over 246.346 d, white noise 13240 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.07432 d | 11660 | 1.67 | 7.547 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 3, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (21006 and 6001 ppm): an eclipsing binary at 94.1486 d?) |
| 39.57721 d | 10000 | 1.41 | 7.306 | 3 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 4, 4.4σ; another planet's transit or a gap's edge?)) |
| 43.58135 d | 10960 | 1.67 | 7.211 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 4, 3.9σ; another planet's transit or a gap's edge?)) |
| 14.52455 d | 8962 | 1.46 | 7.185 | 4 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 12, 4.6σ; another planet's transit or a gap's edge?)) |
| 58.10847 d | 10890 | 1.67 | 7.165 | 2 | unstable (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 3, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 5.0σ (21006 and 5311 ppm): an eclipsing binary at 116.2169 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1023 b subtracted; 64,582 points over 1459.45 d, white noise 269.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.63815 d | 107.7 | 0.785 | 5.614 | 0 |  (0 transits with data) |
| 2.348155 d | 37.86 | 1.74 | 5.562 | 555 | candidate |
| 0.9008472 d | 38.76 | 0.634 | 5.554 | 0 |  (0 transits with data) |
| 22.52128 d | 143 | 1.17 | 5.546 | 19 | candidate |
| 23.03122 d | 137.4 | 1.28 | 5.494 | 35 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
