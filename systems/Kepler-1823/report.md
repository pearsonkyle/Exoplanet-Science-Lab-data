# Kepler-1823

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164559875 | 10 | 30 min, 2 min | 140,180 | 2458683 to 2460559 |
| Kepler | kplr009003401 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1823 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.47) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 19.9) | — | 0.01531 +0.00523 −0.00350 | 87.98 +0.18 −0.13 | 0.956 +0.027 −0.067 | 26.88 +1.17 −1.22 | 2.048 +0.845 −0.404 | 235 +187 −95 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 70 transits folded at one period: T0 2455695.17264 ± 0.00183, P 21.1034174 ± 0.0000908 d, 166 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1823 b folded, Kepler](figures/Kepler-1823_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1823 b subtracted; 139,652 points over 1875.84 d, white noise 6057 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.06155 d | 2436 | 3.96 | 7.046 | 4 | candidate |
| 89.35531 d | 2985 | 3.61 | 6.915 | 3 | alias |
| 44.67953 d | 1615 | 5.54 | 6.331 | 5 | alias |
| 99.13378 d | 5608 | 1.86 | 6.229 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 57.04683 d | 4304 | 1.86 | 6.214 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1823 b subtracted; 65,029 points over 1470.42 d, white noise 121.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.451563 d | 38.26 | 1.04 | 6.352 | 11 | candidate |
| 97.08704 d | 94.86 | 2.71 | 6.033 | 14 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, 6.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (47 and 146 ppm): an eclipsing binary at 194.1741 d?) |
| 10.47343 d | 32.8 | 2.19 | 5.709 | 129 | alias |
| 16.8218 d | 35.44 | 2.78 | 5.556 | 82 | candidate |
| 11.06236 d | 37.76 | 1.62 | 5.54 | 118 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

