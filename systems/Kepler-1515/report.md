# Kepler-1515

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417660218 | 11 | 30 min, 2 min | 153,016 | 2458683 to 2460559 |
| Kepler | kplr010795103 | 17 | 29 min, 59 s | 106,546 | 2454954 to 2456424 |

## Kepler-1515 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 13.6 | 0.06204 +0.00115 −0.00113 | 89.92 +0.06 −0.07 | 0.151 +0.131 −0.111 | 106.59 +1.96 −3.07 | 16.110 +0.196 −0.199 | 3850 +144 −138 | ok, 2 windows |
| Kepler | 6 | 6 | 0.951 | 0.06231 +0.00027 −0.00017 | 89.91 +0.05 −0.05 | 0.168 +0.079 −0.098 | 105.88 +1.22 −1.75 | 16.222 +0.033 −0.030 | 3883 +33 −21 | ok, 6 windows |

**All missions on one line:** 8 times over 15.3 yr; T0 2455812.265135 ± 0.001350, P 214.31158701 ± 6.4e-4 d; χ²ᵣ 29.88, scatter 7.46 min (median error 1.14 min). Flags: excess scatter.

Period change (not significant): -14760 ± 17400 ms/yr (ΔBIC -19.47).

![O − C of Kepler-1515 b](figures/Kepler-1515_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 6 transits, TESS 2 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.06230 +0.00023 −0.00019, i 89.91 +0.06 −0.05°, P 214.31168853 d (+1.3e-4 −1.3e-4), converged. Each mission alone: Kepler 0.062313 ± 0.000218, TESS 0.0620447 ± 0.00114 (0.23σ apart).

**Velocities:** no useful velocities.

**Long baseline:** 8 times over 15.26 yr (Kepler 6, TESS 2): dP/dt -14760 ± 17900 ms/yr (ΔBIC 1.397). No flag.

![All published times of Kepler-1515 b](figures/Kepler-1515_b_baseline.svg)

![Kepler-1515 b folded, TESS](figures/Kepler-1515_b_tess_fold.svg)

![Kepler-1515 b folded, Kepler](figures/Kepler-1515_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1515 b subtracted; 152,308 points over 1875.82 d, white noise 2492 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Listed: 95.90532 d (2099 ppm, SNR 12.81, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.90532 d | 2099 | 5.49 | 12.81 | 2 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 18, -3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ (-113 and 2100 ppm): an eclipsing binary at 191.8106 d?) |
| 74.4964 d | 1320 | 5.06 | 10.04 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 21, 6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 8.5σ (2913 and 540 ppm): an eclipsing binary at 148.9928 d?) |
| 82.11545 d | 1395 | 4.63 | 9.944 | 3 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 19, 6.5σ; another planet's transit or a gap's edge?)) |
| 68.2924 d | 1539 | 5.49 | 9.914 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 23, 6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 8.5σ (2866 and 236 ppm): an eclipsing binary at 136.5848 d?) |
| 91.83031 d | 1349 | 5.03 | 9.846 | 3 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 42.5) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1515 b subtracted; 106,233 points over 1470.42 d, white noise 65.79 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.10515 d | 34.62 | 5.27 | 6.348 | 28 | alias |
| 54.38279 d | 27.46 | 8.89 | 6.129 | 25 | candidate (one transit deviates (epoch 4, 5.0σ; another planet's transit or a gap's edge?)) |
| 77.94318 d | 30.5 | 10.9 | 6.07 | 17 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 5, 6.2σ; another planet's transit or a gap's edge?)) |
| 28.05631 d | 48.83 | 1.25 | 5.988 | 21 | alias |
| 58.39287 d | 36.14 | 5.37 | 5.888 | 22 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

