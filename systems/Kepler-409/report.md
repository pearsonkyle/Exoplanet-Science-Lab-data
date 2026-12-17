# Kepler-409

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270619260 | 8 | 2 min, 3 min | 123,815 | 2458683 to 2460533 |
| Kepler | kplr009955598 | 41 | 29 min, 59 s | 1,586,508 | 2454954 to 2456424 |

## Kepler-409 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.4) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | folded (SNR 29.9) | — | 0.01234 +0.00038 −0.00037 | 89.32 +0.03 −0.03 | 0.906 +0.007 −0.008 | 76.03 +2.71 −2.66 | 3.120 +0.061 −0.049 | 152 +10 −9 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 20 transits folded at one period: T0 2455701.66616 ± 0.00261, P 68.9584158 ± 0.000424 d, 105 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (139 velocities: HIRES · Weiss 2024, 97; HARPN HARPN · DRS 3.3.12, 42; left out as too coarse for this planet: MARVELS · Thomas 2016, MARVELS · Thomas 2016 (2), Gaia RVS): the amplitude is not measured: K < 1.781 m/s, mass < 0.01889 M Jup (95%), e 0.811 +0.045 −0.070, ω 204.0 +171.3 −13.7°. The catalogue: K 1.6 m/s, 0.01887811 M Jup, e 0.69.

![Kepler-409 b folded, Kepler](figures/Kepler-409_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-409 b subtracted; 123,356 points over 1849.78 d, white noise 614.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.09852 d | 362.2 | 1.38 | 6.794 | 4 | alias (odd/even depths differ by 3.4σ; odd/even depths differ by 3.1σ (202 and 535 ppm): an eclipsing binary at 130.1970 d?) |
| 80.47003 d | 562.9 | 1.07 | 6.722 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 89.41114 d | 563 | 1.07 | 6.721 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 59.60743 d | 563 | 1.07 | 6.721 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 39.80083 d | 342 | 2.11 | 6.486 | 3 | candidate (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-409 b subtracted; 1,579,746 points over 1470.43 d, white noise 93.05 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.45962 d | 68.2 | 0.842 | 9.752 | 13 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 16, 25.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.9σ (22 and 119 ppm): an eclipsing binary at 174.9192 d?) |
| 98.39432 d | 41.19 | 2.5 | 9.189 | 12 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 10, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (23 and 53 ppm): an eclipsing binary at 196.7886 d?) |
| 88.82462 d | 21.24 | 6.37 | 8.959 | 15 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 11, 13.1σ; another planet's transit or a gap's edge?)) |
| 52.83776 d | 54.53 | 0.712 | 8.863 | 20 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 27, 27.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.7σ (102 and 19 ppm): an eclipsing binary at 105.6755 d?) |
| 81.63413 d | 36.36 | 2.15 | 8.628 | 18 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 27.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

