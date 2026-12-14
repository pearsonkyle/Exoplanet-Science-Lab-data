# Kepler-1269

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158559018 | 11 | 30 min, 10 min, 2 min | 84,815 | 2458683 to 2460559 |
| Kepler | kplr009011825 | 15 | 29 min | 57,578 | 2454965 to 2456424 |

## Kepler-1269 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.21) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | folded (SNR 15.3) | — | 0.01101 +0.00037 −0.00039 | 89.57 +0.31 −0.38 | 0.288 +0.208 −0.201 | 38.09 +1.62 −3.44 | 7.253 +0.127 −0.163 | 121 +8 −8 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455705.23106 ± 0.00649, P 37.3331436 ± 0.000575 d, 116 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1269 b folded, Kepler](figures/Kepler-1269_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1269 b subtracted; 84,318 points over 1875.84 d, white noise 5359 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.63157 d | 18100 | 4.35 | 21.07 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 18.6σ; another planet's transit or a gap's edge?)) |
| 68.19295 d | 14990 | 4.01 | 18.26 | 3 | threshold (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 313.5; odd/even depths differ by 24.8σ; odd/even depths differ by 24.8σ (45990 and 1614 ppm): an eclipsing binary at 136.3859 d?) |
| 73.06387 d | 15260 | 4.01 | 17.9 | 3 | threshold (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 320.7; odd/even depths differ by 22.3σ; odd/even depths differ by 22.3σ (-1281 and 36994 ppm): an eclipsing binary at 146.1277 d?) |
| 61.0765 d | 9163 | 5.61 | 17.54 | 5 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 17, 24.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.1σ; odd/even depths differ by 11.2σ (15034 and 3289 ppm): an eclipsing binary at 122.1530 d?) |
| 68.97715 d | 12770 | 4.01 | 17.17 | 3 | threshold (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 333.3; odd/even depths differ by 25.6σ; odd/even depths differ by 25.6σ (45993 and 1933 ppm): an eclipsing binary at 137.9543 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1269 b subtracted; 57,381 points over 1459.45 d, white noise 147.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.641434 d | 65.64 | 0.545 | 6.399 | 0 |  (0 transits with data) |
| 17.76806 d | 90.92 | 1.12 | 6.361 | 14 | candidate |
| 71.35868 d | 105.1 | 3.3 | 6.322 | 16 | candidate (odd/even depths differ by 3.0σ (60 and 160 ppm): an eclipsing binary at 142.7174 d?) |
| 25.06616 d | 95.37 | 1.22 | 6.074 | 27 | alias |
| 30.69906 d | 58.71 | 3.74 | 5.961 | 39 | candidate (one transit deviates (epoch 25, 3.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

