# Kepler-1054

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159441326 | 3 | 2 min | 51,979 | 2460313 to 2460533 |
| Kepler | kplr008492026 | 9 | 29 min | 33,443 | 2454965 to 2456424 |

## Kepler-1054 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 4.24) | — | — | — | — | — | — | — | not run |
| Kepler | 163 | folded (SNR 34) | — | 0.01451 +0.00066 −0.00042 | 87.24 +1.96 −2.66 | 0.376 +0.250 −0.260 | 7.79 +0.53 −1.18 | 4.000 +0.071 −0.106 | 211 +20 −12 | ok, 162 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 175 transits folded at one period: T0 2455693.24877 ± 0.00344, P 4.3065616 ± 0.0000351 d, 211 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1054 b folded, Kepler](figures/Kepler-1054_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1054 b subtracted; 51,676 points over 220.278 d, white noise 9526 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.92518 d | 2898 | 6.76 | 7.073 | 4 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 13, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (4486 and 1263 ppm): an eclipsing binary at 31.8504 d?) |
| 23.00688 d | 2489 | 7.05 | 6.441 | 4 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 9, 5.1σ; another planet's transit or a gap's edge?)) |
| 22.38283 d | 3123 | 4.49 | 6.259 | 4 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 9, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.8σ (4919 and 1128 ppm): an eclipsing binary at 44.7657 d?) |
| 17.64503 d | 3649 | 3.5 | 6.219 | 5 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 12, 4.2σ; another planet's transit or a gap's edge?)) |
| 18.66284 d | 2227 | 7.13 | 5.94 | 5 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 11, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (3550 and 769 ppm): an eclipsing binary at 37.3257 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1054 b subtracted; 33,325 points over 1459.45 d, white noise 200.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.85913 d | 140.8 | 1.82 | 5.407 | 20 | candidate |
| 1.857895 d | 44.66 | 0.939 | 5.188 | 0 |  (0 transits with data) |
| 3.726832 d | 51.7 | 1.28 | 4.963 | 108 | candidate |
| 1.579537 d | 31.81 | 1.33 | 4.81 | 296 | candidate |
| 4.059167 d | 37.15 | 2.42 | 4.75 | 168 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)
