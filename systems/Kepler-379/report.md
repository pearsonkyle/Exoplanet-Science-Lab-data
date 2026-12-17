# Kepler-379

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184167421 | 8 | 30 min, 2 min | 128,852 | 2458683 to 2460559 |
| Kepler | kplr003867615 | 15 | 29 min | 52,286 | 2454954 to 2456424 |

## Kepler-379 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 4.46) | — | — | — | — | — | — | — | not run |
| Kepler | 54 | folded (SNR 16.1) | — | 0.01127 +0.00034 −0.00039 | 88.94 +0.22 −0.20 | 0.480 +0.074 −0.087 | 25.96 +1.10 −0.98 | 5.257 +0.140 −0.153 | 127 +8 −9 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 62 transits folded at one period: T0 2455683.72242 ± 0.00454, P 20.0983615 ± 0.000215 d, 115 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-379 b folded, Kepler](figures/Kepler-379_b_kepler_fold.svg)

## Kepler-379 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 14 | folded (SNR 19) | — | 0.01868 +0.00063 −0.00060 | 89.13 +0.04 −0.05 | 0.845 +0.015 −0.017 | 55.26 +2.16 −1.95 | 4.928 +0.133 −0.114 | 349 +24 −22 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455680.93298 ± 0.00416, P 62.7841684 ± 0.000615 d, 275 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-379 c folded, Kepler](figures/Kepler-379_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-379 b, Kepler-379 c subtracted; 128,333 points over 1875.84 d, white noise 7881 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 33.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.56091 d | 36280 | 1.72 | 30.41 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 45.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.9σ (1630 and 36321 ppm): an eclipsing binary at 125.1218 d?) |
| 94.67713 d | 41170 | 1.31 | 29.92 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 46.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 51.9σ; odd/even depths differ by 52.3σ (5789 and 189735 ppm): an eclipsing binary at 189.3543 d?) |
| 98.27668 d | 37600 | 1.31 | 28.8 | 2 | candidate (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 47.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 52.5σ; odd/even depths differ by 53.0σ (5595 and 190680 ppm): an eclipsing binary at 196.5534 d?) |
| 84.9888 d | 40610 | 1.24 | 28.75 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 46.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 52.1σ; odd/even depths differ by 52.6σ (4359 and 193730 ppm): an eclipsing binary at 169.9776 d?) |
| 74.37489 d | 37810 | 1.24 | 28.66 | 2 | candidate (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 47.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 52.3σ; odd/even depths differ by 52.9σ (5862 and 193738 ppm): an eclipsing binary at 148.7498 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-379 b, Kepler-379 c subtracted; 52,105 points over 1470.42 d, white noise 149.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6343325 d | 15.46 | 1.85 | 7.159 | 1686 | threshold |
| 1.26867 d | 18.3 | 1.96 | 6.158 | 851 | alias |
| 0.7929438 d | 16.24 | 1.54 | 6.147 | 1307 | candidate |
| 3.593172 d | 49.22 | 0.731 | 6.027 | 0 |  (0 transits with data) |
| 1.428504 d | 28.2 | 0.835 | 5.879 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

