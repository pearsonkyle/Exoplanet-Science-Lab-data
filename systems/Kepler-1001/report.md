# Kepler-1001

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405719252 | 2 | 2 min | 29,661 | 2460480 to 2460559 |
| Kepler | kplr011074178 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-1001 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.47) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 33.1) | — | 0.02491 +0.00063 −0.00051 | 89.50 +0.33 −0.43 | 0.232 +0.173 −0.153 | 26.59 +0.80 −1.49 | 4.095 +0.063 −0.069 | 621 +32 −25 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455697.62632 ± 0.0035, P 14.3050902 ± 0.000119 d, 654 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1001 b folded, Kepler](figures/Kepler-1001_b_kepler_fold.svg)

## Kepler-1001 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.42) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 14.7) | — | 0.01595 +0.00069 −0.00061 | 89.20 +0.56 −0.55 | 0.283 +0.172 −0.197 | 20.15 +1.08 −1.26 | 3.382 +0.152 −0.189 | 254 +22 −19 | ok, 118 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455690.77213 ± 0.00295, P 9.1818504 ± 0.0000642 d, 257 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1001 c folded, Kepler](figures/Kepler-1001_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1001 b, Kepler-1001 c subtracted; 29,497 points over 79.3179 d, white noise 29700 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.183863 d | 15460 | 0.646 | 5.848 | 6 | candidate |
| 6.720608 d | 13340 | 0.785 | 5.602 | 6 | candidate |
| 3.545103 d | 12190 | 0.582 | 5.408 | 9 | alias |
| 8.164661 d | 11980 | 1.11 | 5.365 | 5 | candidate |
| 4.600376 d | 7988 | 1.63 | 5.346 | 8 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1001 b, Kepler-1001 c subtracted; 51,328 points over 1459.45 d, white noise 421.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.76198 d | 384.5 | 3.4 | 7.732 | 14 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 3, 11.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.1σ (534 and 226 ppm): an eclipsing binary at 137.5240 d?) |
| 59.00305 d | 504.4 | 1.75 | 7.679 | 18 | threshold (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 4, 9.6σ; another planet's transit or a gap's edge?)) |
| 29.50191 d | 276.6 | 2.56 | 7.321 | 35 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 8, 11.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (155 and 399 ppm): an eclipsing binary at 59.0038 d?) |
| 66.82287 d | 248.2 | 5.74 | 7.295 | 17 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 3, 12.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.4σ (390 and 89 ppm): an eclipsing binary at 133.6457 d?) |
| 98.61097 d | 511.1 | 2.32 | 6.956 | 11 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 2, 10.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

