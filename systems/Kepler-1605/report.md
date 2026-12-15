# Kepler-1605

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158394902 | 12 | 30 min, 2 min | 155,196 | 2458683 to 2460559 |
| Kepler | kplr010329196 | 18 | 29 min | 65,260 | 2454954 to 2456424 |

## Kepler-1605 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | folded (SNR 11.5) | — | 0.01304 +0.00110 −0.00096 | 88.59 +0.06 −0.06 | 0.951 +0.006 −0.006 | 38.62 +1.35 −1.37 | 5.911 +0.222 −0.251 | 170 +30 −24 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 17 transits folded at one period: T0 2455681.77571 ± 0.00494, P 85.7567655 ± 0.000998 d, 97.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1605 b folded, Kepler](figures/Kepler-1605_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1605 b subtracted; 154,506 points over 1875.84 d, white noise 3172 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.32889 d | 7443 | 1.73 | 13.82 | 2 | unstable (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 3, 17.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.1σ; odd/even depths differ by 20.1σ (28211 and 1817 ppm): an eclipsing binary at 174.6578 d?) |
| 68.1074 d | 5663 | 1.88 | 12.96 | 3 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 5, 19.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.1σ; odd/even depths differ by 21.0σ (27531 and 1827 ppm): an eclipsing binary at 136.2148 d?) |
| 71.05101 d | 5924 | 1.88 | 12.78 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 4, 19.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.9σ; odd/even depths differ by 20.9σ (1580 and 27531 ppm): an eclipsing binary at 142.1020 d?) |
| 90.18944 d | 5532 | 1.88 | 12.69 | 2 | unstable (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 3, 19.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.0σ; odd/even depths differ by 21.0σ (27531 and 1816 ppm): an eclipsing binary at 180.3789 d?) |
| 91.32034 d | 2011 | 6.6 | 11.33 | 3 | candidate (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 202.8) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1605 b subtracted; 65,041 points over 1470.42 d, white noise 98.16 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.94584 d | 98.66 | 1.32 | 6.584 | 16 | candidate |
| 39.93645 d | 77.55 | 1.46 | 6.386 | 30 | candidate |
| 71.09839 d | 90.01 | 1.91 | 6.351 | 18 | candidate |
| 2.958447 d | 14.46 | 2.44 | 5.935 | 459 | candidate |
| 17.74757 d | 48.24 | 1.43 | 5.896 | 67 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

