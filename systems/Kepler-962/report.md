# Kepler-962

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271546798 | 9 | 30 min, 10 min, 2 min | 84,959 | 2458683 to 2460559 |
| Kepler | kplr009597058 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-962 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 109 | folded (SNR 39.4) | — | 0.02280 +0.00051 −0.00047 | 88.36 +0.10 −0.10 | 0.766 +0.021 −0.026 | 26.68 +0.93 −0.85 | 2.335 +0.058 −0.041 | 520 +24 −21 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 121 transits folded at one period: T0 2455691.83919 ± 0.00191, P 12.0570497 ± 0.0000543 d, 416 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-962 b folded, Kepler](figures/Kepler-962_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-962 b subtracted; 84,533 points over 1875.84 d, white noise 4815 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.35949 d | 5491 | 3.33 | 10.78 | 4 | alias (single event: one transit carries 76% of the SNR²) |
| 68.02747 d | 6398 | 3.33 | 10.59 | 3 | alias (single event: one transit carries 82% of the SNR²) |
| 93.53753 d | 5664 | 3.62 | 10.55 | 3 | alias (single event: one transit carries 81% of the SNR²) |
| 83.39972 d | 7431 | 2.38 | 10.39 | 3 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 13, -3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.7σ (2577 and 9060 ppm): an eclipsing binary at 166.7994 d?) |
| 87.41454 d | 7860 | 2.02 | 10.37 | 3 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 8, -3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-962 b subtracted; 64,977 points over 1470.42 d, white noise 147.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.42228 d | 196.3 | 7.36 | 11.11 | 14 | residue (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 23.1; odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (127 and 265 ppm): an eclipsing binary at 186.8446 d?) |
| 88.59349 d | 226.5 | 5 | 11.09 | 14 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 19.4) |
| 81.39849 d | 169.1 | 9.84 | 11.08 | 16 | residue (inconsistent depths: χ²/dof 30.3; odd/even depths differ by 8.4σ; odd/even depths differ by 8.0σ (324 and 75 ppm): an eclipsing binary at 162.7970 d?) |
| 91.46318 d | 193.8 | 6.74 | 10.87 | 15 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 20.0) |
| 64.37863 d | 182.2 | 6.5 | 10.63 | 17 | candidate (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 26.0) |

![Periodogram, Kepler](figures/residual_kepler.svg)
