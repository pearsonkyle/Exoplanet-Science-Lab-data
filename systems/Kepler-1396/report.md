# Kepler-1396

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270954695 | 4 | 2 min | 74,422 | 2460313 to 2460559 |
| Kepler | kplr008760040 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1396 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.74) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | folded (SNR 15.1) | — | 0.01261 +0.00043 −0.00041 | 89.47 +0.35 −0.39 | 0.246 +0.163 −0.160 | 26.60 +0.99 −1.25 | 5.101 +0.148 −0.148 | 159 +11 −10 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 80 transits folded at one period: T0 2455703.20259 ± 0.0045, P 18.2205699 ± 0.000194 d, 147 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1396 b folded, Kepler](figures/Kepler-1396_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1396 b subtracted; 74,102 points over 246.344 d, white noise 21790 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6738915 d | 1906 | 1.07 | 5.54 | 154 | candidate |
| 0.7235197 d | 2211 | 0.781 | 5.321 | 143 | candidate |
| 13.59772 d | 10270 | 1.11 | 5.31 | 5 | alias (single event: one transit carries 57% of the SNR²) |
| 12.12775 d | 6264 | 1.48 | 5.2 | 9 | alias |
| 12.41008 d | 6155 | 1.83 | 5.175 | 7 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1396 b subtracted; 64,535 points over 1459.45 d, white noise 240.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Listed: 7.351039 d (90.6 ppm, SNR 10.38, 181 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.351039 d | 90.6 | 2.61 | 10.38 | 181 | threshold |
| 14.70208 d | 95.74 | 2.67 | 7.802 | 89 | alias |
| 3.675527 d | 49.37 | 2.45 | 7.728 | 361 | alias (inconsistent depths: χ²/dof 1.3; odd/even depths differ by 6.8σ; odd/even depths differ by 6.7σ (8 and 93 ppm): an eclipsing binary at 7.3511 d?) |
| 36.75461 d | 126.1 | 3.11 | 7.09 | 37 | alias |
| 22.05295 d | 96.1 | 3 | 6.899 | 62 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

