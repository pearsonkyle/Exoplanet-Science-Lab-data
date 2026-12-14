# Kepler-1382

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184014439 | 8 | 30 min, 10 min, 2 min | 85,248 | 2458683 to 2460559 |
| Kepler | kplr003969687 | 15 | 29 min | 52,286 | 2454954 to 2456424 |

## Kepler-1382 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 17.9) | — | 0.00881 +0.00024 −0.00025 | 89.17 +0.59 −0.89 | 0.192 +0.191 −0.137 | 13.32 +0.31 −0.73 | 9.279 +0.117 −0.134 | 78 +4 −4 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 75 transits folded at one period: T0 2455694.02225 ± 0.00831, P 16.3583862 ± 0.00032 d, 69.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1382 b folded, Kepler](figures/Kepler-1382_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1382 b subtracted; 84,842 points over 1875.84 d, white noise 3190 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 27.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.07491 d | 214100 | 0.426 | 100.4 | 1 | residue (1 transit with data) |
| 66.55372 d | 142200 | 0.426 | 88.94 | 0 | residue (0 transits with data; odd/even depths differ by 92.3σ (308989 and 28654 ppm): an eclipsing binary at 133.1074 d?; odd/even transits offset by 12.0 min (11.2σ): an eccentric eclipsing binary at 133.1074 d?) |
| 95.70301 d | 138600 | 0.426 | 84.51 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 7, 68.9σ; another planet's transit or a gap's edge?)) |
| 62.28705 d | 133300 | 0.426 | 84.32 | 1 | residue (1 transit with data) |
| 94.34941 d | 129200 | 0.518 | 80.05 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1382 b subtracted; 52,122 points over 1470.42 d, white noise 112.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.16668 d | 233.7 | 2.82 | 13.82 | 13 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 2, 31.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.9σ; odd/even depths differ by 10.8σ (61 and 426 ppm): an eclipsing binary at 164.3334 d?) |
| 93.65044 d | 237.1 | 3.2 | 13.73 | 11 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 2, 31.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 7.8σ (63 and 341 ppm): an eclipsing binary at 187.3009 d?) |
| 91.51417 d | 233.8 | 2.93 | 13.58 | 12 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 2, 31.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 7.5σ (94 and 354 ppm): an eclipsing binary at 183.0283 d?) |
| 73.58996 d | 227.7 | 2.95 | 13.51 | 13 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 2, 31.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.5σ; odd/even depths differ by 9.6σ (76 and 402 ppm): an eclipsing binary at 147.1799 d?) |
| 83.34894 d | 240.2 | 2.84 | 13.37 | 11 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 2, 31.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.0σ; odd/even depths differ by 10.9σ (56 and 451 ppm): an eclipsing binary at 166.6979 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

