# Kepler-1758

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169932440 | 1 | 2 min | 18,823 | 2460340 to 2460367 |
| Kepler | kplr004860678 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1758 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.84) | — | — | — | — | — | — | — | not run |
| Kepler | 138 | folded (SNR 17.4) | — | 0.01429 +0.00055 −0.00046 | 88.84 +0.78 −0.82 | 0.261 +0.161 −0.177 | 12.69 +0.56 −0.60 | 5.831 +0.247 −0.224 | 204 +16 −13 | ok, 137 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 145 transits folded at one period: T0 2455698.56173 ± 0.00475, P 9.9771951 ± 0.000112 d, 203 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1758 b folded, Kepler](figures/Kepler-1758_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1758 b subtracted; 18,739 points over 27.6585 d, white noise 30610 ppm; periods 0.5 to 13.829 d; the periodogram's noise floor is SNR 2.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.441105 d | 7128 | 7.25 | 4.647 | 4 | alias (single event: one transit carries 91% of the SNR²; odd/even depths differ by 3.5σ; odd/even depths differ by 3.8σ (3161 and 16310 ppm): an eclipsing binary at 16.8822 d?) |
| 6.617293 d | 13810 | 1.83 | 4.293 | 3 | alias |
| 5.365103 d | 7242 | 5.92 | 4.247 | 5 | candidate (single event: one transit carries 86% of the SNR²) |
| 1.066761 d | 4362 | 2.18 | 3.93 | 24 |  |
| 1.267726 d | 5331 | 1.59 | 3.898 | 20 |  |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1758 b subtracted; 64,567 points over 1459.45 d, white noise 400.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.99. Listed: 3.03357 d (68.29 ppm, SNR 9.275, 444 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.03357 d | 68.29 | 4.22 | 9.275 | 444 | threshold |
| 6.067063 d | 71.31 | 4.52 | 7.129 | 225 | alias |
| 1.516824 d | 36.32 | 3.1 | 5.967 | 885 | alias (odd/even depths differ by 6.4σ; odd/even depths differ by 6.4σ (76 and -2 ppm): an eclipsing binary at 3.0336 d?) |
| 9.100711 d | 89.05 | 3.04 | 5.938 | 148 | alias |
| 79.52997 d | 204.3 | 4.03 | 5.559 | 19 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

